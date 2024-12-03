## ⚡ 문제가 뭐였나요?

새로고침을 하면 클라이언트의 로그인 상태가 리셋되어 로그인/회원가입 페이지가 뜨지만, 실제로는 세션이 유지되고 있음.

---

## 🔍 문제 원인

새로 고침하면 context API로 관리 중인 로그인 상태가 새롭게 생성되는 것이 원인이었다.

⇒ 실제 서버와의 세션은 유지 중…

---

## ✨ 해결 방법

403 에러가 발생하면 로그인되지 않은 상태로 처리되는데, 이를 **API에서 403을 던지면 로그인 페이지로 리디렉션**하고, **정상적인 데이터가 오면 로그인 상태 화면을 보여주는 방식**으로 처리.

<aside>

### 구현 중 생긴 문제

 **`useEffect`의 무한 루프**

- **문제**: `useEffect`에서 `login` 함수가 의존성 배열에 포함되어 있을 때, `login`이 실행되면서 상태 변경이 일어나고, 그로 인해 `useEffect`가 계속 실행되는 무한 루프에 빠짐.
- **해결 방법**: `login` 함수는 상태 변경을 일으키지 않으므로 의존성 배열에서 제외하여 **무한 루프를 방지**.

```tsx
useEffect(() => {
  setCoinCode(selectedOrder === '매수' ? 'KRW' : 'BTC');
  reset();

  if (data) {
    login(); // 로그인 상태 확인
    if (selectedOrder === '매수') {
      setMyAsset(data[0] ? data[0].amount : 0);
    } else {
      setMyAsset(data[1] ? data[1].amount : 0);
    }
  }
}, [data, selectedOrder]); // login 함수는 의존성 배열에서 제외

```

</aside>