1. 기본 실행 관련 명령어:
    
    ```bash
    # 서비스 생성 및 시작 (백그라운드)
    docker compose up -d
    
    # 서비스 생성 및 시작 (포그라운드)
    docker compose up
    
    # 특정 서비스만 시작
    docker compose up -d service-name
    
    # 서비스 중지 (컨테이너 유지)
    docker compose stop
    
    # 서비스 중지 및 컨테이너 삭제
    docker compose down
    
    # 서비스 일시 중지
    docker compose pause
    
    # 일시 중지된 서비스 재개
    docker compose unpause
    
    # 서비스 재시작
    docker compose restart
    
    ```
    
2. 빌드 관련 명령어:
    
    ```bash
    # 서비스 빌드
    docker compose build
    
    # 특정 서비스만 빌드
    docker compose build service-name
    
    # 캐시 없이 빌드
    docker compose build --no-cache
    
    # 빌드하고 실행
    docker compose up --build
    
    ```
    
3. 상태 확인 명령어:
    
    ```bash
    # 실행 중인 서비스 목록
    docker compose ps
    
    # 모든 서비스 목록 (중지된 것 포함)
    docker compose ps -a
    
    # 서비스 로그 확인
    docker compose logs
    
    # 실시간 로그 확인
    docker compose logs -f
    
    # 특정 서비스의 로그만 확인
    docker compose logs service-name
    
    # 서비스의 프로세스 확인
    docker compose top
    
    ```
    
4. 설정 관련 명령어:
    
    ```bash
    # compose 파일 설정 확인
    docker compose config
    
    # compose 파일 문법 검사
    docker compose config --quiet
    
    # 다른 경로의 compose 파일 사용
    docker compose -f /path/to/docker-compose.yml up
    
    ```
    
5. 리소스 관리 명령어:
    
    ```bash
    # 사용하지 않는 리소스 정리
    docker compose rm
    
    # 중지된 서비스의 컨테이너 삭제
    docker compose rm -f
    
    # 모든 리소스 삭제 (컨테이너, 네트워크)
    docker compose down
    
    # 볼륨까지 삭제
    docker compose down -v
    
    # 이미지까지 삭제
    docker compose down --rmi all
    
    # 고아 컨테이너 삭제 (compose 파일에 정의되지 않은 컨테이너)
    docker compose down --remove-orphans
    
    ```
    
1. 스케일링 및 실행:
    
    ```bash
    # 서비스 스케일 조정
    docker compose up -d --scale service-name=3
    
    # 실행 중인 컨테이너에서 명령어 실행
    docker compose exec service-name command
    
    # 새 컨테이너 생성하여 명령어 실행
    docker compose run service-name command
    
    # 서비스의 이벤트 확인
    docker compose events
    
    ```
    
2. 네트워크 관련:
    
    ```bash
    # 네트워크 목록 확인
    docker compose network ls
    
    # 네트워크 생성
    docker compose network create
    
    # 네트워크 삭제
    docker compose network rm
    
    ```
    
3. 이미지 관련:
    
    ```bash
    # 사용 중인 이미지 목록
    docker compose images
    
    # 이미지 pull
    docker compose pull
    
    # 특정 서비스의 이미지만 pull
    docker compose pull service-name
    
    ```
    

유용한 옵션들:

- `d`: 백그라운드 실행
- `-build`: 시작 전 이미지 빌드
- `f`: 다른 compose 파일 지정
- `-no-deps`: 링크된 서비스 실행하지 않음
- `-force-recreate`: 컨테이너 강제 재생성
- `v`: 볼륨 삭제
- `-rmi`: 이미지 삭제
- `-no-cache`: 캐시 사용하지 않음
- `t`: 타임아웃 지정