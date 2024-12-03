## ⚡ 문제가 뭐였나요?

- 문제 상황
필요한 권한만 할당하여 생성하기 위해
Preview 기능인 **`Fine-grained personal access tokens`** 을 사용하여 토큰을 생성하였는데
권한 에러로 git action이 수행되지 않는 문제

---

## 🔍 문제 원인

- 원인 분석:
    - **`Fine-grained personal access tokens`** 로 모든 Repo에 권한의 Token을 만들어도 개인 repo만 가능하다.
    - 만약 조직의 repo에도 권한을 주려면 조직으로부터 권한을 할당 받아야 한다.
- 시도해본 것들:
    - 여러가지 권한을 할당해 보았다. (나중에 **`Fine-grained personal access tokens`**으로 생성 가능할 때는 `Action` 권한만 주면된다.)
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/c06d719e-6632-4327-89a7-f2f77c2e41e6/image.png)
        

---

## ✨ 해결 방법

- class token으로 다음과 같이 설정해 주면 된다.
- workflow 체크시 repo쪽은 모드 선택된다.

![image](https://github.com/user-attachments/assets/7d4b57a7-58b2-4805-833d-438c5d07df07)