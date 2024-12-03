BooBit 서비스가 신뢰를 잃지 않기 위해선, 가장 우선 되어야 할 점이 바로 데이터의 전송 속도와 대용량 데이터처리입니다.

따라서 데이터 전송 프로토콜을 정하기 위한 기준은 낮은 Latency와 높은 throughput입니다.

우선적으로 Latency을 고려합니다. 

1. Latency
2. Throughput

# SSE와 WebSocket 비교

## SSE와 WebSocket

주식 시세와 같은 실시간 정보를 주고받을 때를 가정해봅시다.
서버가 일방적으로 클라이언트에게 정보를 제공하는 상황이라면 폴링, SSE(Server Sent Event)와 WebSocket  방식 중 하나를 활용할 수 있습니다. 폴링은 클라이언트의 요청이 선행되어야 하므로 클라이언트의 요청에 의존합니다. 따라서 우리의 논의에서 제외하겠습니다.

<div align=center>
<img width="800" src="https://file.notion.so/f/f/28495c90-fb3b-46d8-be02-ea6455ef1fa2/e1d91147-2482-405c-b03d-082f636b9566/image.png?table=block&id=1339186d-993c-80af-8ba6-cb852d574ef2&spaceId=28495c90-fb3b-46d8-be02-ea6455ef1fa2&expirationTimestamp=1733277600000&signature=mJsDlzfakYM8MUWNLLWKUjrTyBN3AVXGfRPqRxbUyqw&downloadName=image.png" />
</div>
<br/>

SSE는 HTTP 프로토콜을 기반으로 하고 HTTP 연결을 재사용하며, 자동 재연결 기능을 내장하고 있습니다.
반면 WebSocket은 WS 또는 WSS 프로토콜을 사용하고 표준 기능에 자동 재연결은 없기에 라이브러리를 사용하지 않는다면 재연결은 직접 구현해야 합니다.

## SSE와 WebSocket 성능비교

### 1. 브라우저의 TCP 연결 제한

HTTP/1.1을 사용한다고 가정했을 때 하나의 도메인에 대한 최대 TCP 연결을 6개로 제한하는 브라우저의 정책에 제한받을 수 있습니다.

이런 경우 HTTP/2를 사용하면 하나의 TCP 연결 내에서 여러 개의 스트림을 동시에 처리하여 이 제한을 우회할 수 있습니다. 다만, HTTP/2를 사용하더라도 각 메시지마다 HTTP 헤더 오버헤드가 발생하기 때문에 WebSocket보다는 성능이 낮을 수 있습니다.

### 2. Throughput 비교

환경에 따라 차이가 있을 수 있지만, 일반적으로 처리량(Throughput)은 WebSocket이 SSE보다 1.5배-2배 높습니다. 이는 WebSocket이 최소한의 프로토콜 오버헤드만을 가지고 있어 메시지당 추가되는 데이터가 매우 적기 때문입니다.

따라서 낮은 지연 시간이 중요하다면 WebSocket을 사용하는 것이 바람직합니다.

### 3. 브라우저 호환성

더불어 WebSocket과 달리 SSE는 IE를 지원하지 않습니다. 따라서 브라우저 호환성 측면에서 WebSocket이 더 나은 선택이 될 수 있습니다.

## 로컬에서 직접 비교해보자

<div align=center>
<img width="500" src="https://file.notion.so/f/f/28495c90-fb3b-46d8-be02-ea6455ef1fa2/f35e1443-6c88-468d-8ba1-577007c8824c/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-04_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_12.46.47.png?table=block&id=1339186d-993c-805d-a662-d7b23f40fdab&spaceId=28495c90-fb3b-46d8-be02-ea6455ef1fa2&expirationTimestamp=1733277600000&signature=XfCj_x1rPe9GsXEUQKXAitlxjSFeIITl0l8oZQXeH08&downloadName=%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2024-11-04+%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB+12.46.47.png"/>
</div>
<br/>

메시지 전달 방향:  서버 → 클라이언트(단방향)
주기(interval) : 2ms
시험 시간 : 각각 10초

시험 결과 latency와 throughput 모두 WebSocket이 우수한 것으로 드러났습니다.      

# ws 모듈과 socket.io 라이브러리 비교

ws는 WebSocket의 '로우레벨 구현체'로, 최소한의 추상화만 제공하는 반면 socket.io는 WebSocket을 포함한 여러 전송 방식을 추상화한 '하이레벨 라이브러리'입니다.

따라서 ws는 순수 WebSocket 프로토콜만 구현하며 기본적인 이벤트 핸들링만을 제공합니다. 또한 재연결이 필요한 경우 직접 구현해야 합니다.

socket.io는 ws와는 달리 다음과 같은 다양한 기능을 제공합니다:

- 자동 재연결
- 룸(room)과 네임스페이스(namespace) 지원
- 이벤트 기반 통신과 브로드캐스팅 기능
- 바이너리 데이터 전송 지원

socket.io는 기능의 다양성 면에서 ws를 능가합니다. 하지만 추가 기능으로 인해 WebSocket 상위에 추가 레이어가 필요하게 됩니다. 각 메시지에 패킷 타입, 네임스페이스 등 추가 메타데이터가 포함되어 이로 인한 지연 시간이 발생합니다.

## 로컬에서 직접 비교해보자

<div align=center>
<img width="500" src="https://file.notion.so/f/f/28495c90-fb3b-46d8-be02-ea6455ef1fa2/6e7ad7cf-63b4-4dc0-a341-d8b0e1ee574e/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-03_%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE_11.47.59.png?table=block&id=1339186d-993c-8059-a75d-e1673b8e0212&spaceId=28495c90-fb3b-46d8-be02-ea6455ef1fa2&expirationTimestamp=1733277600000&signature=vuebczm3HBfmiT1pGejaRZdK9x4Kb3JvL4jQ2JXteJc&downloadName=%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA+2024-11-03+%E1%84%8B%E1%85%A9%E1%84%92%E1%85%AE+11.47.59.png"/>
</div>
<br/>

직접 ws와 [socket.io](http://socket.io/) 라이브러리를 비교해본 결과, 로컬 환경에서 EchoServer의 RTT를 측정했을 때 18B 크기의 메시지를 100번 왕복하는데 걸리는 시간을 측정한 결과, ws가 socket.io보다 2.36배 빠른 RTT를 보였습니다.

이 실험은 로컬 환경 내에서 이뤄졌으므로 채널 딜레이가 없습니다.

따라서 순수 Throughput의 차이가 2.36배 차이가 난다는 결과입니다.