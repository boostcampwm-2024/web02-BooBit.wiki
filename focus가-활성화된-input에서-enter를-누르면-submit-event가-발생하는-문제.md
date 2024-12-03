## ⚡ 문제가 뭐였나요?

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/6baaddb9-8ffd-44a5-ba96-fd77ff47047f/c44da971-71c8-4b0f-abfa-310610bc09e8.png)

focus가 활성화된 input에서 enter를 누르면 submit event가 발생하는 문제

---

## 🔍 문제 원인

- 원인 분석
    
    form 태그 내부에 있는 input은 입력이 focus 되어있을 때 enter를 누르면 submit evnet가 발생
    

---

## ✨ 해결 방법

enter key가 눌렸을 때 아무 일도 없도록 이벤트 추가

```tsx
const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
  if (e.key === 'Enter') {
    e.preventDefault();
  }
};

return (
  <form className="w-[100%] mb-[1rem]">
    <input
	    // (...)
      onKeyDown={handleKeyDown}
    />
  </form>
  );

```

---

## 📚 참고한 자료

https://zoetechlog.tistory.com/139