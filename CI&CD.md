---

# 자동

## 1. 변경 사항 모니터링

- **Main branch로 push 되거나 pr merge 되었을 때 동작합니다.**

<img width="300" src="https://github.com/user-attachments/assets/003e0725-f3c4-4659-8faf-da96ec23b710">

- **수정된 파일이 어떤 기능에 해당되는지 확인합니다. 
(외부 워크 플로우 사용)**

<img width="400" src="https://github.com/user-attachments/assets/c1ae69c2-ef7a-474d-ac82-b2b6b80538dc" />

## 2. 시그니처 생성

- **N Cloud에서 사용해야 하는 공통 Signature Key 생성 합니다.**

<img width="400" src="https://github.com/user-attachments/assets/68792953-7f29-4071-aa32-223d8a94d748" />


## 3. 변경된 기능 빌드

- **서비스 변경이 있거나 공통으로 사용하는 Library의 변경이 있을 때 다음 워크플로우 실행합니다.**

<img width="400" src="https://github.com/user-attachments/assets/54cd080f-c9da-490e-958d-507172b8bf1b" />

- **다음과 같은 steps으로 SourceBuild에 빌드 요청**

<img width="400" src="https://github.com/user-attachments/assets/e4b90b06-54cf-45a4-a865-e5f116e72a89" />


---

# 아직 수동

## 4. 배포

**선행 작업 → nks 접근을 위한 kubeConfig를 환경변수로 설정해야 합니다.
kubernetes 폴더 내에서 명령을 수행합니다.**

- **초기화 (시크릿 및 init sql)**
    
    ```bash
    kubectl apply -k .\common\
    ```
    
- **database 실행 (1회)**
    
    ```bash
    # Service DB
    kubectl apply -k .\database\auth\
    kubectl apply -k .\database\balance\
    kubectl apply -k .\database\transaction\
    
    # Session DB
    kubectl apply -f .\redis\session.yaml
    ```
    
- **service 실행**
    
    ```bash
    kubectl apply -k .\service\auth\
    kubectl apply -k .\service\balance\
    kubectl apply -k .\service\transaction\
    kubectl apply -f .\service\static\deployment.yaml
    ```
    
- **ALB 실행**
    
    ```bash
    kubectl apply -f .\ingress\alb.yaml
    ```
    
- **LB 실행(only Dev)**
    
    ```bash
    kubectl apply -f .\ingress\devonly
    ```
    

---

- 임시
    
    ```
    docker tag auth-service:latest [boobit-ncr.kr.ncr.ntruss.com/auth-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/auth-service:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/auth-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/auth-service:latest)
    
    docker tag balance-service:latest [boobit-ncr.kr.ncr.ntruss.com/balance-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/balance-service:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/balance-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/balance-service:latest)
    
    docker tag transaction-service:latest [boobit-ncr.kr.ncr.ntruss.com/transaction-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/transaction-service:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/transaction-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/transaction-service:latest)
    
    docker tag trade-service:latest [boobit-ncr.kr.ncr.ntruss.com/trade-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/trade-service:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/trade-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/trade-service:latest)
    
    docker tag static-server:latest [boobit-ncr.kr.ncr.ntruss.com/static-server:latest](http://boobit-ncr.kr.ncr.ntruss.com/static-server:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/static-server:latest](http://boobit-ncr.kr.ncr.ntruss.com/static-server:latest)
    
    docker tag interval-service:latest [boobit-ncr.kr.ncr.ntruss.com/interval-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/interval-service:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/interval-service:latest](http://boobit-ncr.kr.ncr.ntruss.com/interval-service:latest)
    
    docker tag trading-bot:latest [boobit-ncr.kr.ncr.ntruss.com/trading-bot:latest](http://boobit-ncr.kr.ncr.ntruss.com/trading-bot:latest)
    
    docker push [boobit-ncr.kr.ncr.ntruss.com/trading-bot:latest](http://boobit-ncr.kr.ncr.ntruss.com/trading-bot:latest)
    ```