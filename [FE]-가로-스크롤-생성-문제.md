## ⚡ 문제가 뭐였나요?

주문 창을 넣으면 화면이 일부 넘침

![image](https://github.com/user-attachments/assets/6adc32f3-2750-4d78-aa25-cab47e0e19e7)


---

## 🔍 문제 원인

- 아래는 OrderPanel의 css 들이다. 이거를 하나씩 제거하면서 문제 원인을 탐색했다.

```
<div className="w-full max-w-[35rem] h-[24rem] border-[1px] bg-surface-default border-border-default"
```

⇒ 확인해보니 h 가 길어 세로 스크롤이 생기고, 메인 뷰가 이 변화를 적용하지 못하고 기존 길이를 유지해서 생기는 문제 였음

```tsx
  return (
    <div>
      <Header />
      <Layout paddingX="px-[22vw]" flex={false}>
        <TimeScaleSelector
          selectedTimeScale={selectedTimeScale}
          setSelectedTimeScale={setSelectedTimeScale}
        />
        <Chart data={candleData} scaleType={selectedTimeScale} />
        <div className="w-full flex justify-between py-[0.75rem] overflow-hidden">
          <OrderPanel />
        </div>
      </Layout>
    </div>
```

- 이 중 Layout이 문제였다.

```tsx
const Layout: React.FC<LayoutProps> = ({
  children,
  paddingX = 'px-[15rem]',
  flex = true,
}) => {
  return (
    <div
      className={`w-screen min-h-64 ${flex ? 'flex' : ''} ${paddingX} text-text-light`}
    >
      {children}
    </div>
  );
};
```

---

## ✨ 해결 방법

```jsx
const Layout: React.FC<LayoutProps> = ({
  children,
  paddingX = 'px-[15rem]',
  flex = true,
}) => {
  return (
    <div
      className={`w-screen min-h-64 ${flex ? 'flex' : ''} ${paddingX} text-text-light`}
    >
      {children}
    </div>
  );
};
```

w-screen ⇒ w-full

---