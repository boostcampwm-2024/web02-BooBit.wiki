1. 숫자 포맷팅:

```jsx
const number = 1234567.89;

// 기본 사용
console.log(number.toLocaleString());// 1,234,567.89 (미국식)
console.log(number.toLocaleString('ko-KR'));// 1,234,567.89 (한국식)
console.log(number.toLocaleString('de-DE'));// 1.234.567,89 (독일식)

```

1. 통화 표시:

```jsx
const price = 1234.56;

// 통화 옵션 사용
console.log(price.toLocaleString('ko-KR', { style: 'currency', currency: 'KRW' }));
// ₩1,234

console.log(price.toLocaleString('en-US', { style: 'currency', currency: 'USD' }));
// $1,234.56

```

1. 추가 옵션 사용:

```jsx
const num = 123456.789;

// 소수점 자릿수 지정
console.log(num.toLocaleString('ko-KR', {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
}));// 123,456.79// 단위 표시
console.log(num.toLocaleString('ko-KR', {
    style: 'unit',
    unit: 'kilometer'
}));// 123,456.789km

```

1. 날짜에서의 사용:

```jsx
const date = new Date();

// 날짜 형식
console.log(date.toLocaleString('ko-KR'));// 2024. 11. 28. 오후 12:00:00
console.log(date.toLocaleString('en-US'));// 11/28/2024, 12:00:00 PM

```

주요 특징:

- 지역화(Localization): 각 나라별 숫자 표기 방식을 자동으로 적용
- 다양한 옵션: 통화, 단위, 소수점 자릿수 등 세밀한 제어 가능
- 브라우저 호환성: 대부분의 모던 브라우저에서 지원
- 가독성 향상: 큰 숫자를 자동으로 천 단위로 구분해주어 가독성이 좋아짐

주의사항:

1. 브라우저나 실행 환경에 따라 결과가 다를 수 있습니다.
2. 지원하지 않는 로케일이나 옵션을 사용하면 오류가 발생할 수 있습니다.
3. 성능에 민감한 경우 많은 수의 변환 작업은 피하는 것이 좋습니다.