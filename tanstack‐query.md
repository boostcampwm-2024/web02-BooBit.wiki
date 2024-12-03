서버 상태를 효과적으로 관리하기 위한 강력한 데이터 페칭 라이브러리이다. API나 원격 소스에서 데이터를 가져오고 캐싱 및 동기화하는 작업을 간소화해 준다.

이 프로젝트에서는 아래의 기능을 주로 사용하였다.

- useQuery
- useInfiniteQuery
- useMutation

## useQuery

`useQuery`를 이용해 서버의 데이터를 fetch 해올 수 있다.

`useQuery` 를 통해 `data` `isPending` `isLoading` `isError` `error` 등 다양한 상태를 사용할 수 있다. `queryFn` 에 Promise를 반환하는 HTTP 요청 함수를 지정하고, `queryKey` 에는 해당 요청을 식별하는 키를 지정한다. `queryKey` 를 통해 HTTP 요청을 식별하고 캐싱에 활용할 수 있다.

```tsx
import { useQuery } from '@tanstack/react-query';
import getAvailableAssetApi from '../api/getAvailableAssetApi';

const useGetAvailableAsset = ({ currencyCode }: { currencyCode: string }) => {
  return useQuery({
    queryKey: ['available'],
    queryFn: () => getAvailableAssetApi({ currencyCode }),
  });
};

export default useGetAvailableAsset;
```

- `getAvailableAssetApi`
    
    ```tsx
    const apiUrl = import.meta.env.VITE_BALANCE_URL;
    const getAvailableAssetApi = async ({ currencyCode }: { currencyCode: string }) => {
      const response = await fetch(`${apiUrl}/api/users/available/${currencyCode}`, {
        method: 'GET',
        credentials: 'include',
      });
    
      if (!response.ok) {
        throw new Error(response.status.toString());
      }
    
      return response.json();
    };
    
    export default getAvailableAssetApi;
    ```
    
- 사용
    
    ```tsx
      const { data, refetch } = useGetAvailableAsset({ currencyCode: coinCode });
    ```
    

<aside>

### 🫥v5에서 사라진 onError, onSuccess

이번 프로젝트에서 React-Query를 도입하기 전, 한 번 사용해본 경험이 있었다. 경험을 기반으로 fetch의 결과에 따라 onError, onSuccess를 통해 에러와 성공을 제어하고자 했다. 근데 v5부터는 deprecated 되었다고 한다… 원인은 사이드 이펙트를 제거하기 위함이었다.

그러면 어떻게 에러와 성공을 다룰까? 결론적으로 전역 콜백을 사용하였다.

```tsx
new QueryClient({
  queryCache: new QueryCache({
    onSuccess: () => {
      login();
    },
    onError: (error, query) => {
      if (error instanceof Error) {
        if (error.message === '403') {
          logout();
          if (!query.queryKey.includes('available')) {
            addToast(errorMessages[403], 'error');
            navigate('signin');
          }
        }
      }
    },
  }),
})
```

</aside>

## useInfiniteQuery

[[무한 스크롤 구현하기](https://www.notion.so/cb105ce61a4f46b0885d589ab7a09e77?pvs=21)](https://www.notion.so/cb105ce61a4f46b0885d589ab7a09e77?pvs=21) 

## useMutation

서버 데이터를 변경하는 요청은 (POST, DELETE 등) 대부분 특정 이벤트가 발생할 때 실행되어야 한다. 이 때 useMutation을 사용한다.

```tsx
import { useMutation, useQueryClient } from '@tanstack/react-query';
import postBuyApi from '../api/postBuyApi';
import { useToast } from '../../../shared/store/ToastContext';
import errorMessages from '../../../shared/consts/errorMessages';
import successMessages from '../../../shared/consts/successMessage';

const usePostBuy = () => {
  const { addToast } = useToast();
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: postBuyApi,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['available'] });
      addToast(successMessages.buy, 'success');
    },
    onError: (error: unknown) => {
      if (error instanceof Error) {
        if (error.message.startsWith('Not'))
          addToast(errorMessages[400].insufficientBalance, 'error');
        else if (error.message.startsWith('coin'))
          addToast(errorMessages[400].coinCode, 'error');
        else addToast(errorMessages.default.buy, 'error');
      } else { 
        addToast(errorMessages.default.general, 'error');
      }
    },
  });
};

export default usePostBuy;
```

- `postBuyApi`
    
    ```tsx
    import { RequestDataType } from '../model/RequestDataType';
    
    const apiUrl = import.meta.env.VITE_TRANSACTION_URL;
    const postBuyApi = async (requestData: RequestDataType) => {
      const response = await fetch(`${apiUrl}/api/orders/limit/buy`, {
        method: 'POST',
        credentials: 'include',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(requestData),
      });
    
      if (!response.ok) {
        if (response.status === 404) {
          const error = await response.json();
          throw new Error(error.message);
        }
        throw new Error(response.status.toString());
      }
    
      return response.ok;
    };
    
    export default postBuyApi;
    
    ```
    
- 사용
    
    ```tsx
      const { mutate: orderBuy } = usePostBuy();
      
        const handleMainClick = (e: React.MouseEvent<HTMLElement, MouseEvent>) => {
        e.preventDefault();
    
        const requestParam = {
          coinCode: 'BTC',
          amount: Number(amount.replace(/,/g, '')),
          price: Number(tradePrice.replace(/,/g, '')),
        };
        orderBuy (requestParam);
      };
    ```
    

---

## ReactQueryDevTools

React Query에는 전용 개발자 도구이다. 별도의 패키지로 설치 후 사용할 수 있다.

```tsx
npm i @tanstack/react-query-devtools
```

```tsx
import { Routes, Route, useNavigate } from 'react-router-dom';
import { QueryCache, QueryClient, QueryClientProvider } from '@tanstack/react-query';

const App = () => {
  return (
    <QueryClientProvider client={queryClient}>
      <ReactQueryDevtools />
      <Routes>
        // ...
      </Routes>
    </QueryClientProvider>
  );
};

export default App;
```

---

- 참고 자료
    
    https://tanstack.com/query/latest/docs/framework/react/reference/useInfiniteQuery#useinfinitequery
    
    https://velog.io/@eunjios/React-TanStack-Query-React-Query-%EC%82%AC%EC%9A%A9%ED%95%B4-%EB%B3%B4%EA%B8%B0#%EC%84%9C%EB%B2%84-%EB%8D%B0%EC%9D%B4%ED%84%B0-fetch-%ED%95%B4%EC%98%A4%EA%B8%B0---usequery
    
    https://www.moonkorea.dev/React-TanStack-Query-v5-%EC%82%B4%ED%8E%B4%EB%B3%B4%EA%B8%B0-(%EB%A6%AC%EC%95%A1%ED%8A%B8%EC%BF%BC%EB%A6%AC)
    
    https://tkdodo.eu/blog/react-query-error-handling#the-global-callbacks
    
    https://tech.kakaopay.com/post/react-query-1/
    
    https://tech.kakaopay.com/post/react-query-2/
    
    https://tech.kakao.com/posts/523