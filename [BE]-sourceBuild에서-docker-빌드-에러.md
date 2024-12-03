## ⚡ 문제가 뭐였나요?

- 문제 상황: sourceBuild에서 docker 빌드 에러

---

## 🔍 문제 원인

- 원인 분석:
    - 특정 서비스별로 Dockerfile 위치를 지정해주고 있음
    - 프로젝트의 최상단에서 Dockerfile을 지정해서 실행하지 않고, 해당폴더로 이동한 다음 docker build 하는 것으로 보임

---

## ✨ 해결 방법

- mv 로 Dockerfile의 위치를 최상단으로 이동시키고 빌드 진행

---