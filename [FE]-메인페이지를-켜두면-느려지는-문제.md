## ⚡ 문제가 뭐였나요?

- 문제 상황: 메인페이지를 켜두면 반응이 늦어지고 컴퓨터가 느려지는 문제

---

## 🔍 문제 원인

- 원인 분석:
    - 작업 관리자를 켜보니 CPU가 50이상 넘어가고 있었음
    1. trade의 길이가 길어짐
        
        → id
        
    
    2 콘솔창의 에러 메시지
    
    ![image](https://github.com/user-attachments/assets/dc20c69b-87f2-49bd-9196-9da767cc6277)
    

---

## ✨ 해결 방법

### 1번. 끝도 없이 늘어나는 trade

최대 개수를 두었다.

```tsx
    case 'TRADE': {
          const tradePrevData = receivedData.data;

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
```

### 2번. 동일 key

```jsx
   {tradeRecords &&
          tradeRecords.length !== 0 &&
          tradeRecords.map((r, i) => (
            <TradeRecordsRow
              key={r.amount + '.' + r.price **+ i**}
              flex
              styles="even:bg-surface-hover-light"
            >
              <TradeRecordsCell start>
                <span>{formatDate(r.date).slice(5, 10)}</span>
                <span className="ml-[0.5rem] text-text-dark">{formatDate(r.date).slice(11)}</span>
              </TradeRecordsCell>
              <TradeRecordsCell>{r.price.toLocaleString()}</TradeRecordsCell>
              <TradeRecordsCell
                styles={r.gradient === 'POSITIVE' ? 'text-positive' : 'text-negative'}
              >
                {r.amount}
              </TradeRecordsCell>
              <TradeRecordsCell end>{r.tradePrice.toLocaleString()}</TradeRecordsCell>
            </TradeRecordsRow>
          ))}
```

또는 이런 설정을 바꿨어요:

1. key 값에 i 추가
    
    → 이러면 렌더링 문제 발생