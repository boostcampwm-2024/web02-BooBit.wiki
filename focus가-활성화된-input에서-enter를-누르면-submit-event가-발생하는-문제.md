## ⚡ 문제가 뭐였나요?

![image](https://github.com/user-attachments/assets/14d39761-d395-48ec-9d33-140a2c99aea7)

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