## ⚡ 문제가 뭐였나요?

새로 고침하면 차트가 뜨지 않는 상황, 체결 내역은 잘 들어옴

https://github.com/user-attachments/assets/eb7c5962-27f4-4098-8d96-802c6a156649

---

## 🔍 문제 원인

- INIT이 안들어올 떄가 있다

⇒ msw websocket으로 서버를 세팅하면서 체결과 호가를 동시에 보내면 후의 것이 누락될 떄가 있었다. 동시에 보내면 문제인가?

웹소켓 연결 시점과 컴포넌트 렌더링 타이밍 불일치.

메인 컴포넌트가 렌더링되기 전에 이미 웹소켓이 연결되어 이미 init 이벤트를 보낸 것. 그래서 init이벤트는 처리되지 못하고 넘어감

![image](https://github.com/user-attachments/assets/1c687aa4-6516-4503-a9b0-a0e2804a05a9)

<aside>

**문제 분석(개발자 도구)**

- network 창 확인
    
     → ws init 이벤트 보냄
    
- 컴포넌트 내에서 서버가 보낸 이벤트 수신 시점을 breakpoint로 설정하여 debugger
    
     → init 이벤트가 잡힐 때도 있고 아닐 때도 있음
    

⇒ 컴포넌트 렌더링 이전에 웹소켓이 이미 연결되어 초기 데이터(`init` 이벤트)가 전송되었으나, 처리되지 못함.

</aside>

### 시도해본 것들

1. 차트 데이터 로딩 시 렌더링
    
    → 빈 칸만 잘 보임
    
    ```tsx
          {candleData ? (
              <Chart data={candleData} scaleType={selectedTimeScale} />
            ) : (
              <div className="h-[460px] bg-surface-default"></div>
            )}
    
    ```
    
2. 연결 메시지를 보내지 않고 useEffect로만 보내기
    
    → 이건 아예 데이터 자체가 안들어옴
    
    ```tsx
        ws.onopen = () => {
          console.log('웹소켓 연결 완료');
          // WebSocket 연결 후 CANDLE_CHART_INIT 요청 보내기 (예: "1min" timeScale)
          const initMessage = {
            event: 'CANDLE_CHART_INIT',
            timeScale: '1sec', // 원하는 시간 단위로 변경 가능
          };
          ws.send(JSON.stringify(initMessage));
        };
    
    ```
    
    ```tsx
    useEffect(() => {
        const initMessage = {
          event: 'CANDLE_CHART_INIT',
          timeScale: selectedTimeScale,
        };
        sendMessage(JSON.stringify(initMessage));
      }, [selectedTimeScale]);
    ```
    

---

## ✨ 해결 방법

`useEffect`로 컴포넌트 렌더링 이후 웹소켓 연결을 보장.

![image](https://github.com/user-attachments/assets/7f98c77a-9bca-4668-9554-3888c08781ca)

```tsx
const Home = () => {
  const socketRef = useRef<WebSocket | null>(null);
  const messageQueue: string[] = [];

  // WebSocket 연결 및 메시지 처리
  useEffect(() => {
    const ws = new WebSocket(socketUrl);
    socketRef.current = ws;

    ws.onopen = () => {
      while (messageQueue.length > 0) {
        ws.send(messageQueue.shift()!);
      }
    };

    ws.onmessage = (event) => {
      const receivedData = JSON.parse(event.data);

      switch (receivedData.event) {
        default:
          break;
      }
    };

    // WebSocket 연결 종료 시
    return () => {
      ws.close();
      socketRef.current = null;
    };
  }, []);

  return ()}
```