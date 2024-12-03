## ⚡ 문제가 뭐였나요?

- 문제 상황: 배포 해보니 블랙 스크린
- 에러 메세지
    
    ```tsx
    till in CONNECTING state.
        at index-Btvl7XRD.js:67:127799
        at _l (index-Btvl7XRD.js:40:24225)
        at br (index-Btvl7XRD.js:40:42237)
        at index-Btvl7XRD.js:40:40591
        at E (index-Btvl7XRD.js:25:1584)
        at MessagePort.K (index-Btvl7XRD.js:25:1953)
    ```
    

---

## 🔍 문제 원인

- 원인 분석: 웹소켓이 open 되기 전에 클라이언트에서 이벤트 전송
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/e56fe28c-c306-404b-ac25-44cd1caa13bb/image.png)
    

---

## ✨ 해결 방법

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/0cb24c83-9a68-476a-a833-34f722fc02e7/image.png)

소켓 `open` 이벤트 후 메시지 전송.

웹소켓이 열리지 않은 경우 메시지를 큐에 저장해 이후 전송.

```jsx
  const socketRef = useRef<WebSocket | null>(null);
  const messageQueue: string[] = [];
 
  useEffect(() => {
    const ws = new WebSocket(socketUrl);
    socketRef.current = ws;

    ws.onopen = () => {
      while (messageQueue.length > 0) {
        ws.send(messageQueue.shift()!);
      }
    };

    ws.onmessage = (event) => {
    };

    return () => {
      ws.close();
    };
  }, []);

  const sendMessage = (message: object) => {
    const serializedMessage = JSON.stringify(message);
    if (socketRef.current && socketRef.current.readyState === WebSocket.OPEN) {
      socketRef.current.send(serializedMessage);
    } else {
      messageQueue.push(serializedMessage);
    }
  };

  useEffect(() => {
    sendMessage({
      event: 'CANDLE_CHART_INIT',
      timeScale: selectedTimeScale,
    });
    setIsLoading(true);
    setTradeRecords([]);
  }, [selectedTimeScale]);
```