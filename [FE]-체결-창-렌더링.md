## ⚡ 문제가 뭐였나요?

- 문제 상황
    1. 최신 순으로 정렬되어야 하는 체결창 이전 데이터가 있는 현상
    2. 시간 scale을 변경하면 체결창이 멈추는 현상

---

## 🔍 문제 원인

- 원인 분석: 둘의 원인은 동일하였다.
    
    2번 문제는 이전 데이터들이 많아 스크롤을 덮어서 멈추는 것처럼 보이는 것이였다.
    
    → 스크롤 내려보면 밑에서 렌더링 중

https://github.com/user-attachments/assets/38754988-244c-4625-a8a9-b28d04dc8eaf


<aside>

**배포 환경과 동일한 문제 만들기**

로컬에서는 INIT이 렌더링 하면서 두 번 보내져서 key가 겹치는 문제가 발생… 그래서 같은 데이터가 두 개 생겨 에러 때문에 컴퓨터가 느려짐

https://chatgpt.com/c/674a9b80-207c-800b-910a-b6bac109fadd

⇒ 잠시 개발 환경에서 React.StrictMode 제거

⇒ 이렇게 하니 배포 환경과 동일한 문제가 생긴다(~~기쁜데 슬픔~~)

</aside>

**데이터 fetch에는 문제가 없는 듯하다**

1. 디버깅 해본 결과 문제 x
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/2581b051-4c61-40f0-8923-14ce2186280d/image.png)
    

화면 이슈가 터졌는데 데이터는 올바르다

**렌더링의 문제**

현재 각 레코드를 효율적으로 렌더링하기 위해 각 trade id를 key로 하고 있다. 근데 이러다 보니 에러가 터진듯하다. 

아래 처럼 index 값으로 주면 괜찮다.

```tsx
tradeRecords.map((r, i) => (
            <TradeRecordsRow key={`${r.tradeId}${i}`} flex styles="even:bg-surface-hover-light">
              </
              TradeRecordsRow >
```

---

## ✨ 해결 방법

```tsx
tradeRecords.map((r, i) => (
            <TradeRecordsRow key={`${r.tradeId}${i}`} flex styles="even:bg-surface-hover-light">
              </
              TradeRecordsRow >
```

---