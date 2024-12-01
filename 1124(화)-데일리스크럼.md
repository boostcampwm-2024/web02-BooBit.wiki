## 어제 한 일

- 경희
    - 입출금 내역
    - 매수 매도
    - 미체결 내역
    - msw
        - 주문 취소 API
        - 내 거래 내역 API
- 태래
    - Interval 모듈 생성
        - @nest/schedule 모듈 → Cron 데코레이터를 사용하여 TimeScale별 특정 메소드가 동작되도록 구현
        - ‘초’ Candle 데이터 생성 후 각 TimeScale에 Candle Data를 update 하는 방식으로 구현
        - 데이터 업데이트 이후 DB 저장 및 사용자에게 전파되어야 하므로 50ms 지연을 주었음
    - Trade 모듈 머지 중 REDIS_HOST, REDIS_PORT를 TRADE_REDIS_URL 로 수정하였음.
- 건욱
    - 거래 조회 API 작성
- 지혜
    - 주문 취소 API

## 오늘 할 일

- 경희
    - msw 웹 소켓
        - 체결
        - 호가
- 태래
    - TRADE_REDIS_URL 확인 필요
    - 쿠버네티스에 MongoDB ReplicaSet 매니패스트 작성
        - 어렵다면 Cloud MongoDB를 사용해봐도 좋을 듯 (크레딧으로 가능하다면)
    - 가능하다면 MongoDB 로컬 테스트 환경을 만들어보기
- 건욱
    - redis pub/sub 채널 등록 → trade-redis
- 지혜
    - 주문 취소 api 테스트 코드 작성 후 PR

- 미체결
    - 미체결량 구현

→ 거래 내역에서 부분 완료는 삭제

→ 완료 ⇒ 체결

거래 내역

⇒ filled, canceled, paritially canceled

미체결

⇒ pending, paritially filled( 부분 체결 ⇒ 부분 미체결)

이슈:

일부 체결이 된 상황에서 취소

⇒ 이미 체결이 된 것 → 부분 체결

⇒ 남아있던 것 → 부분 취소

미체결 ⇒ 부분 취소 / 부분 완료