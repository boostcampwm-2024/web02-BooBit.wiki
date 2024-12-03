
> 🏬 행 별로 색을 달리 입히기 위해 방법을 찾아보다가 table을 사용하여 구현하였다.



**table(테이블) 태그 : 데이터 표를 만드는 태그.**

- tr 태그 : 테이블의 행을 만드는 태그.
- th 태그 : 테이블의 열(타이틀-제목)을 만드는 태그.
- td 태그 : 테이블의 열을 만드는 태그.

> `TradeRecordsRow` → `tr`
`TradeRecordsCell` → `td`
> 

```tsx
import formatDate from '../../shared/model/formatDate';
import { RecordType } from '../../shared/types/RecordType';
import TradeRecordsRow from './UI/TradeRecordRow';
import TradeRecordsCell from './UI/TradeRecordsCell';

interface TradeRecordsProps {
  tradeRecords: RecordType[] | undefined;
}

const TradeRecords: React.FC<TradeRecordsProps> = ({ tradeRecords }) => {
  return (
    <table className="w-full h-[30rem] mb-12 border-[1px] bg-surface-default border-border-default text-text-light">
      <thead>
        <TradeRecordsRow>
          <td colSpan={4} className="text-display-bold-20">
            체결
          </td>
        </TradeRecordsRow>
        <TradeRecordsRow flex styles="bg-surface-hover-light">
          <TradeRecordsCell start>체결시간</TradeRecordsCell>
          <TradeRecordsCell>체결가격(KRW)</TradeRecordsCell>
          <TradeRecordsCell>체결량(BTC)</TradeRecordsCell>
          <TradeRecordsCell end>체결금액(KRW)</TradeRecordsCell>
        </TradeRecordsRow>
      </thead>
      <tbody className="block max-h-[25rem] overflow-y-auto">
        {tradeRecords &&
          tradeRecords.length !== 0 &&
          tradeRecords.map((r, i) => (
            <TradeRecordsRow key={`${r.tradeId}${i}`} flex styles="even:bg-surface-hover-light">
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
      </tbody>
    </table>
  );
};

export default TradeRecords;
```

## Issues

### 스크롤 적용하기

table의 tbody의 max-height값을 지정해 주고, overflow-y를 scroll로 지정해주어 넘는 높이는 스크롤로 볼 수 있다.

```css
table tbody {
  display: block;
  max-height: 100px;
  overflow-y: scroll;
}
```

여기서 display: block;을 지정해주는 이유는, **table의 기본 display는 "table"이기 때문에, max-height 설정이 적용되지 않아서 block으로 지정해주는 것**이다.

### 행 단위 색 입히기

```tsx
tr:nth-child(even) {
            background-color: yellow;
        }
```

현재 프로젝트에서는 tailwind를 사용하기 때문에 아래처럼 적용해주었다.

```tsx
<TradeRecordsRow key={`${r.tradeId}${i}`} flex styles="even:bg-surface-hover-light" />
```

- 참고 자료
    
    [[[HTML] table 태그(tr 태그, th 태그, td 태그, table 속성)](https://jinnnkcoding.tistory.com/106)](https://jinnnkcoding.tistory.com/106)
    
    [[[CSS] Table tbody에 스크롤 적용하기](https://bumday.tistory.com/94)](https://bumday.tistory.com/94)
    
    [[02. CSS_테이블 행단위 색 입히기(2)](https://algoogle.tistory.com/25)](https://algoogle.tistory.com/25)