## ⚡ 문제가 뭐였나요?

paddingX의 값을 동적으로 받아, 컴포넌트를 재사용하고자 함

```tsx
const Layout: React.FC<LayoutProps> = ({ children, paddingX = '15rem' }) => {
  return (
    <div className={`w-screen min-h-64 px-[${paddingX}]`}>
      {children}
    </div>
  );
};
```

실제 실행해봤을 때 인자로 넘긴 paddingX는 잘 적용되어 class에 적용이 되었지만, CSS는 적용되지 않았다. 즉, class만 생성된 상황

---

## 🔍 문제 원인

tailwindCSS에 대한 이해가 부족하여 발생한 문제였다.

<aside>

Tailwind CSS는 클래스 이름을 찾는 방식은 다음과 같다. 코드 자체를 분석하거나 실행하지 않고, 정규 표현식을 사용하여 클래스 이름처럼 보이는 모든 문자열을 그대로 추출한다.

Tailwind가 클래스 이름을 추출하는 방식 덕분에, 소스 코드에서 완전하고 끊어지지 않은 문자열로만 존재하는 클래스 이름을 찾는다. 따라서 클래스 이름을 문자열 보간이나 결합으로 동적으로 생성하면 Tailwind는 해당 클래스를 감지하지 못하고, 그 클래스에 대한 CSS를 생성하지 않는다. 그래서 **동적으로 스타일링하려면 항상 완전한 클래스 이름을 사용해야 한다**

https://tailwindcss.com/docs/content-configuration#class-detection-in-depth

</aside>

---

## ✨ 해결 방법

class 값 자체를 변수로 받아오도록 하였다.

```tsx
const Layout: React.FC<LayoutProps> = ({ children, paddingX = 'px-[15rem]' }) => {
  return <div className={`w-screen min-h-64 ${paddingX}`}>{children}</div>;
};
```

---

## 📚 참고한 자료

https://jiwoo84.tistory.com/173

https://moon-ga.github.io/tailwind_css/2-dynamic-classnames/