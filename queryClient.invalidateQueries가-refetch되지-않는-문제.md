## ⚡ 문제가 뭐였나요?

첫 번째 입출금 이벤트에만 자산 내역이 refetch되는 문제

의도는 모든 입출금 이벤트에 refetch가 되어야 한다.

https://github.com/user-attachments/assets/2193b40f-511f-467c-9002-daa30bdfffea

---

## 🔍 문제 원인

목록은 서버에서 가져 오는데 컴포넌트가 업데이트 되지 않은 것인가? 해서 확인해보니 쿼리 자체가 실행 x

```tsx
const BASE_URL = 'http://localhost:3100';

const getAssetsApi = async () => {
  console.log('실행');
  const response = await fetch(`${BASE_URL}/api/users/assets`, {
    method: 'GET',
    credentials: 'include',
    headers: {
      'Content-Type': 'application/json',
    },
  });
  
  ...
};

```

https://github.com/user-attachments/assets/461a6fc9-717b-42f7-97e7-4d4633a5bdb1

---

## ✨ 해결 방법

- queryClient를 외부에 선언
    
    → error 처리 과정에서 react 훅을 사용하므로 컴포넌트 안에 있어야 함
    
    → useState로 처리
    

```
import { Routes, Route, useNavigate } from 'react-router-dom';
import Home from '../pages/Home';
import MyPage from '../pages/MyPage';
import SignIn from '../pages/SignIn';
import SignUp from '../pages/SignUp';
import {
  MutationCache,
  QueryCache,
  QueryClient,
  QueryClientProvider,
} from '@tanstack/react-query';
import { useAuthActions } from '../shared/store/auth/authActions';
import { useToast } from '../shared/store/ToastContext';
import Toast from '../shared/UI/Toast';
import errorMessages from '../shared/consts/errorMessages';
import { useState } from 'react';

const App = () => {
  const navigate = useNavigate();
  const { logout } = useAuthActions();
  const { addToast } = useToast();

  const [queryClient] = useState(
    new QueryClient({
      queryCache: new QueryCache({
        onError: (error) => {
          if (error instanceof Error) {
            if (error.message === '403') {
              addToast(errorMessages[403], 'error');
              logout();
              navigate('signin');
            }
          }
        },
      }),
      mutationCache: new MutationCache({
        onError: (error) => {
          if (error instanceof Error) {
            if (error.message === '403') {
              addToast(errorMessages[403], 'error');
              logout();
              navigate('signin');
            }
          }
        },
      }),
    })
  );

  return (
    <QueryClientProvider client={queryClient}>
      <Toast />
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/mypage" element={<MyPage />} />
        <Route path="/signin" element={<SignIn />} />
        <Route path="/signup" element={<SignUp />} />
      </Routes>
    </QueryClientProvider>
  );
};

export default App;

```

---

## 📚 참고한 자료

- https://tkdodo.eu/blog/react-query-fa-qs#2-the-queryclient-is-not-stable
- https://velog.io/@ses2201/TanStack-Query-V5-%EA%B3%B5%ED%86%B5-%EC%97%90%EB%9F%AC-%EC%B2%98%EB%A6%ACFeat.-onError-Error-Boundary
- https://velog.io/@chltjdrhd777/React-Query-%ED%83%90%EA%B5%AC-%EA%B8%B0%EB%A1%9D-Refetch-vs-invalidateQueries