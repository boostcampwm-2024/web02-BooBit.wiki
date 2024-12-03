화면 구성이 완료되었지만 서버의 기능이 나올 때까지 대기 시간 발생

![image](https://github.com/user-attachments/assets/f7d60608-08f8-47fa-9643-2f69c5108249)
https://oliveyoung.tech/blog/2024-01-23/msw-frontend/

# **MSW(Mock Service Worker)?**

- MSW는 브라우저와 Node.js 환경에서 API 요청을 가로채고, 모의 응답을 제공해 서버가 준비되지 않아도 개발 가능하게 돕는 도구.
- 웹소켓 환경까지 설정 가능해 구현하는 프로젝트의 서비스와 유사한 환경을 구성.

## 적용

### 설치

```tsx
npm install msw@latest --save-dev
```

https://mswjs.io/docs/getting-started

### mock handler

- API

```tsx
export const transactionHandlers = [
  //주문 취소 요청 핸들러
  http.delete(`${BASE_URLS.TRANSACTION}/api/orders/*`, () => {
  // 200 OK 응답 반환
  return new HttpResponse();
  
  // 403 Unauthorized 응답 반환
  //   return new HttpResponse('Unauthorized', { status: 403 });
  //}),
];
```

- websocket

```tsx
import { ws } from 'msw';
import { RecordType } from '../../shared/types/RecordType';
import { BuyAndSellType } from '../../shared/types/socket/BuyAndSellType';
import { CandleSocketType } from '../../shared/types/socket/CandleSocketType';

const websocket = ws.link('ws://localhost:3200/ws');

export default [
  websocket.addEventListener('connection', ({ client }) => {
    console.log('클라이언트가 WebSocket에 연결되었습니다.');

    // 첫 데이터 전송
    client.send(
      JSON.stringify({
        event: 'CANDLE_CHART_INIT',
        timeScale: '1min',
        data: generateCandleData(new Date(), 1 * 1000, 50),
      })
    );
    // 충돌나면 하나만 됨
    //client.send(JSON.stringify(generateBuyAndSellData()));

    let lastCandle: CandleSocketType = generateCandle(new Date(), null);
    let timeElapsed = 0;

    const candleInterval = setInterval(() => {
      timeElapsed += 1; // 1초 증가
      const now = new Date();

      // 새로운 캔들 데이터 생성
      const currentCandle = generateCandle(now, lastCandle);

      if (timeElapsed % 3 === 0) {
        // 분기점: 이전 캔들과 현재 캔들 데이터를 전송
        client.send(
          JSON.stringify({
            event: 'CANDLE_CHART',
            timeScale: '1min',
            data: [lastCandle, currentCandle],
          })
        );
      } else {
        // 일반 시점: 현재 캔들 데이터만 전송
        client.send(
          JSON.stringify({
            event: 'CANDLE_CHART',
            timeScale: '1sec',
            data: [currentCandle],
          })
        );
      }

      // 마지막 캔들 업데이트
      lastCandle = currentCandle;
    }, 1000);
    
    const buyAndSellInterval = setInterval(() => {
      client.send(JSON.stringify(generateBuyAndSellData()));
    }, 3000);

    // 연결이 닫히면 interval 정리
    client.addEventListener('close', () => {
      console.log('클라이언트 연결 종료');
      clearInterval(buyAndSellInterval);
      clearInterval(candleInterval);
    });
  }),
];
```

### 적용하기

```tsx
const handlers = [...transactionHandlers, ...balanceHandlers];
export const worker = setupWorker(...handlers);
```

```tsx
async function enableMocking() {
  if (import.meta.env.MODE !== 'development') return;

  const { worker } = await import('../__mocks/browser');

  return worker.start();
}

enableMocking().then(() =>
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  )
);
```

## 후기

- MSW를 통해 API 및 WebSocket 모킹 환경을 구현.
- 서버 연결 시 코드 변화가 거의 없어 생산성을 높임.
- 에러 상태 반환까지 처리해 예외 상황을 테스트하고 로직 안정성 확보.
- 버전 업데이트로 기존 인터넷의 데이터와 공식 문서의 데이터가 다름. 하지만 공식 문서를 천천히 따라하면 쉽게 설치와 사용이 가능하다.

- 참고 자료
    
    https://oliveyoung.tech/2024-01-23/msw-frontend/
    
    https://mswjs.io/