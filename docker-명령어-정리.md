내 서버기준

```bash
#도커파일 기준으로 빌드(이미지 생성) -t 는 서비스 이름
docker build -t balance-service -f apps/balance/DockerFile .
docker run -p 3000:3000 balance-service

#존재하는 이미지 보기 (빌드한 것일수도 있고 pull로 가져온 것일 수도 있음)
docker images

# 윈도우에서 3000번 찾아서 종료
netstat -ano | findstr :3000
taskkill /f /pid 포트번호
```

1. **컨테이너 관련 명령어**
    
    ```bash
    # 컨테이너 실행
    docker run [옵션] 이미지명
      -d: 백그라운드 실행
      -p: 포트 포워딩 (예: -p 8080:80)
      -v: 볼륨 마운트
      --name: 컨테이너 이름 지정
    
    # 컨테이너 목록 확인
    docker ps# 실행 중인 컨테이너
    docker ps -a# 모든 컨테이너# 컨테이너 중지/시작/재시작
    docker stop 컨테이너ID
    docker start 컨테이너ID
    docker restart 컨테이너ID
    
    # 컨테이너 삭제
    docker rm 컨테이너ID
    docker rm -f 컨테이너ID# 실행 중인 컨테이너 강제 삭제
    
    ```
    
2. **이미지 관련 명령어**
    
    ```bash
    # 이미지 검색
    docker search 이미지명
    
    # 이미지 다운로드
    docker pull 이미지명[:태그]
    
    # 이미지 목록 확인
    docker images
    
    # 이미지 삭제
    docker rmi 이미지ID
    
    ```
    
3. **로그 및 정보 확인**
    
    ```bash
    # 컨테이너 로그 확인
    docker logs 컨테이너ID
    docker logs -f 컨테이너ID# 실시간 로그# 컨테이너 상세 정보
    docker inspect 컨테이너ID
    
    # 컨테이너 내부 실행 중인 프로세스
    docker top 컨테이너ID
    
    ```
    
4. **컨테이너 실행 관련**
    
    ```bash
    # 실행 중인 컨테이너에 접속
    docker exec -it 컨테이너ID /bin/bash
    
    # 컨테이너 내부 파일을 호스트로 복사
    docker cp 컨테이너ID:컨테이너내부경로 호스트경로
    
    # 호스트의 파일을 컨테이너로 복사
    docker cp 호스트경로 컨테이너ID:컨테이너내부경로
    
    ```
    
5. **네트워크 관련**
    
    ```bash
    # 네트워크 목록
    docker network ls
    
    # 네트워크 생성
    docker network create 네트워크명
    
    # 네트워크 삭제
    docker network rm 네트워크명
    
    ```
    
6. **볼륨 관련**
    
    ```bash
    # 볼륨 목록
    docker volume ls
    
    # 볼륨 생성
    docker volume create 볼륨명
    
    # 볼륨 삭제
    docker volume rm 볼륨명
    
    ```
    
7. **시스템 관리**
    
    ```bash
    # 사용하지 않는 리소스 정리
    docker system prune
    
    # Docker 시스템 정보
    docker info
    
    # 디스크 사용량 확인
    docker system df
    
    ```
    

주요 옵션들:

- `d`: 백그라운드에서 실행
- `p`: 포트 매핑 (호스트:컨테이너)
- `v`: 볼륨 마운트
- `e`: 환경변수 설정
- `-name`: 컨테이너 이름 지정
- `-network`: 네트워크 지정
- `-rm`: 컨테이너 종료 시 자동 삭제