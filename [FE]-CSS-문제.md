# +10px

## ⚡ 문제가 뭐였나요?

주문창 컴포넌트를 만드는 중에 가로 스크롤이 생기는 문제

![image](https://github.com/user-attachments/assets/62fa8993-3540-4591-b82b-29abc5f3d08d)

---

## 🔍 문제 원인

아래는 OrderPanel의 css 들이다. 이거를 하나씩 제거하면서 문제 원인을 탐색했다.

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

layout의 `w-screen` 를 `w-full` 로 수정

---

# 디바이스 별 배율 상이로 UI 깨짐

## ⚡ 문제가 뭐였나요?

특정 디바이스에서 UI가 깨짐

![image](https://github.com/user-attachments/assets/a559a986-aaed-40e5-8550-4b4401dd8fbb)

1920 x 1080 (100%)

![1920 x 1080 (125%)](https://github.com/user-attachments/assets/ffb6bbee-ad3b-4591-85b5-5f9e8f142a0e)

1920 x 1080 (125%)

---

## 🔍 문제 원인

디바이스 별로 크기와 그 배율이 다르다.

---

## ✨ 해결 방법

**컴포넌트 크기 단위 변경**

rem ⇒ vw

## 📚 참고한 자료

https://brunch.co.kr/@jooiway/28