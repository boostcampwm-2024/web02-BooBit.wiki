## ⚡ 문제가 뭐였나요?

- 문제 상황: trade가 업데이트 될 때마다 매수 가능 금액이 계속 변경

---

## 🔍 문제 원인

- 원인 분석
    
    매수 가능 금액을 설정하는 TRADE가 생성될 때 매수 가능 금액의 미설정 값을 클로저 상태로 가지고 있던 것이 문제. 매번 미설정 값을 토대로 조건을 검사하여 처음 한 번이 아닌 trade가 업데이트 될 때마다 매수 가능 금액도 업데이트 되었던 것이다.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/619fd263-63ba-4209-b030-5b7c76959434/image.png)
    
    ```tsx
     useEffect(() => {
        const ws = new WebSocket(socketUrl);
    
        ws.onmessage = (event) => {
          const receivedData = JSON.parse(event.data);
    
          switch (receivedData.event) {
            case 'TRADE': {
              const tradePrevData = receivedData.data;
    
              if (orderPrice === '' && tradePrevData && tradePrevData.length > 0) {
                setOrderPrice(formatPrice(tradePrevData[0].price));
              }
    
              if (tradePrevData && tradePrevData.length > 0) {
                setCurrentPrice(tradePrevData[0].price);
              }
              setTradeRecords((prevRecords) => {
                const updatedRecords = prevRecords
                  ? [...tradePrevData, ...prevRecords]
                  : [...tradePrevData];
    
                if (updatedRecords.length > MAX_RECORDS) {
                  return updatedRecords.slice(0, MAX_RECORDS - REMOVE_COUNT);
                }
    
                return updatedRecords;
              });
    
              break;
            }
          }
        };
      }, [])
    ```
    

---

## ✨ 해결 방법

```tsx
 const isFirstTradeProcessed = useRef(false);
 
 useEffect(() => {
    const ws = new WebSocket(socketUrl);

    ws.onmessage = (event) => {
      const receivedData = JSON.parse(event.data);

      switch (receivedData.event) {
        case 'TRADE': {
          const tradePrevData = receivedData.data;

          if (!isFirstTradeProcessed.current && tradePrevData && tradePrevData.length > 0) {
            setOrderPrice(formatPrice(tradePrevData[0].price));
            isFirstTradeProcessed.current = true;
          }

          if (tradePrevData && tradePrevData.length > 0) {
            setCurrentPrice(tradePrevData[0].price);
          }
          setTradeRecords((prevRecords) => {
            const updatedRecords = prevRecords
              ? [...tradePrevData, ...prevRecords]
              : [...tradePrevData];

            if (updatedRecords.length > MAX_RECORDS) {
              return updatedRecords.slice(0, MAX_RECORDS - REMOVE_COUNT);
            }

            return updatedRecords;
          });

          break;
        }
      }
    };
  }, [])
```

---