## ⚡ 문제가 뭐였나요?

- 문제 상황: ALB가 정상적으로 동작하지 않는 문제
- 에러 메세지:

![image](https://github.com/user-attachments/assets/455ca457-2061-4b41-b294-0b157be6d425)

```html
<html><body><h1>503 Service Unavailable</h1>
No server is available to handle this request.
</body></html>

```

---

## 🔍 문제 원인

- 원인 분석:
    - ingress 설정을 각 service로 하고 있었는데 NKS에서 지원하는 ALB는 Node단에서 요청을 분산해주는 워크로드 였다.
    
    ![image](https://github.com/user-attachments/assets/741e1ae5-336a-4dff-ad17-c0cb3d96a627)
    ![image](https://github.com/user-attachments/assets/77c0c2f2-62cc-4e1d-9c58-89b5d46d5e40)
    
    - 또한 NCloud의 ALB는 하나의 서비스라도 backend/service에 입력한 서비스가 생성되어있지 않을 때 Target Group을 지정하지 못하는 이유 때문에 정상적으로 생성되지 않았었습니다.

---

## 🎯 앞으로는 이렇게!

- 잘 모르는 분야에서 외부 모듈을 이용할 때는 꼭 docs를 먼저 읽고 작성해보자.