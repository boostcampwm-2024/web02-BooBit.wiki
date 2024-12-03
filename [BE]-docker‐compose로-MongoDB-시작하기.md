<aside>
💡

최종 변경 사항

- **mod**) *docker-compose.tml*
    - transaction-db
        - **mod**) command
        - **mod**) volumes
        - **mod**) heatlhcheck
    - **+**) transaction-db-secondary1
    - **+**) transaction-db-secondary2
- **mod**) *docker_init/mongo_init.js*
    - **+**) exit: 파일 실행 결과 리턴
- **mod**) *.env.exam*
    
    ```
    ...
    TRANSACTION_HOST_DB_PORT_SECONDARY1=32001
    TRANSACTION_HOST_DB_PORT_SECONDARY2=32002
    ```
    
- **created**) *init_mongodb.sh*
</aside>

# 문제1

> ***Prisma가 MongoDB의 단일 노드 환경에서는 트랜잭션을 지원하지 않아 발생하는 문제***
> 

command에 replica-set을 init하는 커멘드를 추가하여 해결

```jsx
...
command:
  mongod --replSet rs0 --bind_ip_all &
  mongosh --host transaction-db:27017 --eval "rs.initiate({_id: 'rs0', members: [{_id: 0, host: 'transaction-db:27017'}]})" ⭐️ 
  tail -f /dev/null

```

# 문제2

> ***replica-set을 초기화하는 커멘드를 추가해 해당 에러는 해결했으나 Authentication 에러가 발생***
> 

유저 생성 ❌ : boobit 데이터베이스의 users 배열이 비어 있는 있습니다.

![image](https://github.com/user-attachments/assets/6e0b8669-0c4a-475a-9ff7-27ee564b6506)

에러의 발생 원인은 replica set 초기화와 스크립트 실행의 순서가 잘못되었기 때문입니다. mongo_init.js는 컨테이너가 처음 시작될 때 실행됩니다. 해당 파일을 `docker-entry-point-initdb.d/` 디렉토리에 마운트 했기에 컨테이너가 처음 시작된 직후 실행됩니다.

하지만 이 시점에서는 replica set이 초기화되기 전이므로 유저가 정상적으로 생성되지 않습니다. replica set이 초기화된 이후에 유저를 생성해야 합니다.

유저 생성 파일인 mongo_init.js을 엔트리 포인트 디렉토리 대신에 `/docker_init/mongo_init.js:/mongo_init.js` 루트 디렉토리로 마운트합니다. 그리고 replica-set을 초기화한 이후에 `mongosh /mongo_init.js` 명령어를 command 하단에 추가합니다. 이러면 replica set이 초기화된 후에 user가 정상적으로 생성됩니다.

```yaml
		    ...	
	
        mongosh /mongo_init.js ⭐️
        tail -f /dev/null
    volumes:
      - transaction-db:/data/db
      - ./docker_init/mongo_init.js:/mongo_init.js ⭐️
```

# 문제3

> ***mongoDB야 죽지마!***
> 

이렇게 replica-set 초기화, 정상적으로 user 생성까지 완료하면 모든 에러는 해결됩니다.

<aside>
💡

**Secondary 노드가 없는 replica-set은 팥없는 찐빵이라는 사실!!**

</aside>

우리는 급한대로 replica-set의 하나의 노드를 primary로 지정해 에러는 해결했습니다. 하지만 **mongoDB가 제공하는 데이터 복제, 자동 장애 복구, 읽기 부하 분산 기능을 활용할 수 없습니다.** 

왜냐하면 Secondary 노드가 있어야 해당 기능들을 사용할 수 있기 때문입니다. 일반적으로 최소 3개의 노드에서 최대 7개 까지의 노드가 권장된다고 합니다. Secondary server을 2개 더 생성해보았습니다.

```jsx
  transaction-db-secondary1:
    image: mongo:8.0
    container_name: transaction-db-secondary1
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MYSQL_USER}
      MONGO_INITDB_ROOT_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "${TRANSACTION_HOST_DB_PORT_SECONDARY1}:27017"
    command:
      - sh
      - -c
      - |
        sleep 5
        mongod --replSet rs0 --bind_ip_all
    volumes:
      - transaction-db-secondary1:/data/db
    healthcheck:
      test: mongosh --eval 'db.runCommand("ping").ok' --quiet
      interval: 10s
      timeout: 5s
      retries: 5
    depends_on:
      - transaction-db

  transaction-db-secondary2:
    image: mongo:8.0
    container_name: transaction-db-secondary2
    restart: always
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MYSQL_USER}
      MONGO_INITDB_ROOT_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "${TRANSACTION_HOST_DB_PORT_SECONDARY2}:27017"
    command:
      - sh
      - -c
      - |
        sleep 5
        mongod --replSet rs0 --bind_ip_all
    volumes:
      - transaction-db-secondary2:/data/db
    healthcheck:
      test: mongosh --eval 'db.runCommand("ping").ok' --quiet
      interval: 10s
      timeout: 5s
      retries: 5
    depends_on:
      - transaction-db

volumes:
  redis-db:
  auth-db:
  balance-db:
  transaction-db:
  transaction-db-secondary1:
  transaction-db-secondary2:
```

transaction-db 데이터가 secondary 서버들로 복제되며 primary server가 죽으면 secondary server가 자동으로 승격됩니다. 이 기능을 통해 데이터 가용성(availability)을 높여 시스템 안정성을 확보할 수 있습니다.

![image](https://github.com/user-attachments/assets/f0780b88-e37c-4b6d-93c2-ef40f4e7d906)

replica-set이 초기화 된 이후, 서버들 중 priority가 가장 높은 서버가 primary 서버가 되고 나머지는 secondary server가 됩니다. 그 후 데이터 동기화가 일어납니다. **~~문제는 이 선출과정이 단순한 조건 체크로는 완전한 준비 상태를 확인하기 어려웠습니다.~~**

~~삽질을 가장 많이 했지만 완전한 솔루션은 발견하지 못했습니다.. sleep 20은 부족했으며 sleep 30 으로 했을 때 5번 이상의 실험에서 모두 성공했습니다. 컴퓨터의 성능에 따라 선출 과정에 걸리는 시간이 상이할 수 있습니다. 선출과정 판단할 수 있는 조건이 있다면 좋겠네요.. 웬만한 건 다 해봤는데 거진 실패했습니다. 내 시간 ㅠㅠ~~

primary 노드가 선출되고 유저가 생성될 수 있는 환경이 만들어지는 시점을 특정하기 어려웠기에 유저가 정상적으로 생성될 때까지 반복해서 생성 명령을 실행하도록 했습니다.

```jsx
// mongo_init.js
db = db.getSiblingDB("boobit");
try {
  db.createUser({
    user: process.env.MONGO_INITDB_ROOT_USERNAME,
    pwd: process.env.MONGO_INITDB_ROOT_PASSWORD,
    roles: [
      { role: "dbAdmin", db: "boobit" },
      { role: "readWrite", db: "boobit" },
    ],
  });
  quit(0); ⭐️
} catch (error) {
  quit(1); ⭐️
}

```

```bash
# init_mongo.sh
until mongosh /mongo_init.js || [ $attempt -eq $max_attempts ]; do
    sleep 3
    attempt=$((attempt + 1))
done
```

docker compose의 healthcheck로 user가 생성되었는지 확인합니다. 이 healthcheck을 통과해야만 정상적으로 컨테이너가 올라갑니다. 바꿔 말하면 컨테이너가 잘 올라갔다면 유저가 정상적으로 생성되었다는 걸 확인할 수 있습니다.

```
		command: ["sh", "/init_mongodb.sh"]
    volumes:
      - transaction-db:/data/db
      - ./docker_init/mongo_init.js:/mongo_init.js
	    - ./docker_init/init_mongodb.sh:/init_mongodb.sh
    healthcheck:
      test: >
        mongosh boobit --eval '
          if (db.getUsers().users.length > 0) {
            exit(0); // 유저 생성!
          } else {
            exit(1); // 유저 생성 yet!
          }
        ' --quiet || exit 1
      interval: 3s
      timeout: 5s
      retries: 30
      start_period: 30s
```

Secondary 노드가 생겼기에, BASE_URL은 다음과 같이 변합니다. 기존의 db url에 secondary server url들이 합쳐진 모습입니다.  

```yaml
mongodb://${MYSQL_USER}:${MYSQL_PASSWORD}@${TRANSACTION_DB}:27017,${TRANSACTION_DB}-secondary1:27017,${TRANSACTION_DB}-secondary2:27017/${MYSQL_DATABASE}?replicaSet=rs0
```

.env.exam에 추가된 포트 번호는 아래와 같습니다.

```bash
TRANSACTION_HOST_DB_PORT_SECONDARY1=32001
TRANSACTION_HOST_DB_PORT_SECONDARY2=32002
```

위 사항들이 세팅된 상태라면 한번 `docker container stop transaction-db`을 실행해보세요 secondary 서버가 primary로 자동 승격되어 기존의 매수, 매도 API가 정상적으로 동작할겁니다!

Authentication 에러 로그가 구체적이지 않아서 에러의 원인을 파악하는데 많은 시간을 소비했습니다. 다행히 user가 생성되지 않는 문제여서 해결 방법은 어렵지 않습니다.

# 후기

이번 에러를 해결하고 mongoDB을 개선하면서 느낀 점: 에러를 쥐잡듯이 하기보다 느긋하게 여유를 갖고 멀리서 조망해야 빠르고 우아하게 해결할 수 있따..