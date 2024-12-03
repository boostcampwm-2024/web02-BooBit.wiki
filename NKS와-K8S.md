## 결론

Kubernetes는 현대 클라우드 네이티브 애플리케이션 운영의 사실상 표준이 되었다.

컨테이너화된 애플리케이션의 배포, 확장, 관리를 자동화함으로써 효율성 극대화

# NKS → NCloud Kubernetes 컨테이너 오케스트레이션 서비스

![image](https://github.com/user-attachments/assets/d4e69760-cddf-4ca9-92f5-44bc9018a89b)

NKS 구조

### 쉬운 Kubernetes 배포 및 관리

작업자 노드와 관리형 제어 영역 간에 안전한 통신을 제공하고, 작업자 노드를 빠르게 프로비저닝하여 애플리케이션을 확장할 수 있습니다. 온디맨드(On-demand) 업그레이드 및 패치를 제공

### 표준 Kubernetes 환경 호환성

표준 Kubernetes를 준수하는 서비스로 네이버 클라우드 플랫폼에서 관리하는 애플리케이션은 표준 Kubernetes 환경에서 관리하는 애플리케이션과 호환

### 컨테이너 상태 모니터링

표준 Kubernetes 컨테이너 상태를 모니터링해 서버가 다운되면 자동으로 재시작하는 등 상황에 따라 필요한 작업을 자동으로 실행하여 안정적인 컨테이너 운영

---

# Kubernetes(k8s)

![image](https://github.com/user-attachments/assets/53fc1455-4dde-48b0-ae8f-52830b8c153c)

# Kubernetes란?

Kubernetes(줄여서 k8s)는 컨테이너화된 애플리케이션의 자동 배포, 스케일링 및 관리를 위한 오픈소스 플랫폼입니다. 2014년 Google이 개발하여 오픈소스로 공개했으며, 현재는 Cloud Native Computing Foundation(CNCF)에서 관리하고 있습니다.

## 주요 특징

### 1. 자동화된 운영 관리

- **자동 배포와 롤백**: 애플리케이션의 배포와 업데이트를 자동화
- **자동 복구(Self-healing)**: 노드 장애 시 자동으로 컨테이너를 재배치 및 재시작
- **수평적 확장**: CPU 사용량 등 메트릭에 따라 자동으로 파드(Pod) 수를 조절

### 2. 컨테이너 오케스트레이션

- **로드 밸런싱**: 트래픽을 여러 컨테이너에 분산
- **스토리지 오케스트레이션**: 로컬, 클라우드 등 다양한 스토리지 시스템 자동 연결
- **구성 관리**: 환경 설정과 비밀 정보를 별도로 관리

### 3. 선언적 구성

- YAML 또는 JSON 파일로 원하는 상태를 정의
- Kubernetes가 현재 상태를 원하는 상태로 자동 조정

## 주요 구성 요소

1. **마스터 노드(Master Node)**
    - API 서버
    - 스케줄러
    - 컨트롤러 매니저
    - etcd (구성 저장소)
2. **워커 노드(Worker Node)**
    - kubelet
    - kube-proxy
    - 컨테이너 런타임(Docker 등)
3. **기본 객체**
    - Pod: 가장 작은 배포 단위
    - Service: 파드 집합에 대한 단일 접점
    - Volume: 데이터 저장소
    - Namespace: 리소스 그룹 분리

## 사용 시 장점

1. **확장성**
    - 수천 개의 노드로 구성된 클러스터 관리 가능
    - 애플리케이션을 손쉽게 스케일 업/다운
2. **이식성**
    - 온프레미스, 퍼블릭 클라우드 등 어디서든 실행 가능
    - 클라우드 벤더 종속성 없음
3. **유연성**
    - 다양한 워크로드 지원
    - 풍부한 생태계와 도구들

## 시작하기

```bash
# Minikube로 로컬 환경에서 시작하기
minikube start

# 기본 명령어
kubectl get pods
kubectl get nodes
kubectl apply -f deployment.yaml

```

## 실제 활용 사례

- Netflix: 콘텐츠 추천 시스템 운영
- Pokemon GO: 게임 서버 운영
- Capital One: 금융 서비스 운영
- 카카오: 메시징 서비스 운영