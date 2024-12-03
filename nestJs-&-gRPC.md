### MSA 통신의 종류

1. REST API
    1. 구현은 쉬우나 실시간 구현에 알맞지 않음
2. gRPC ⭐️
    1. 빠르고 효율적으로 통신
    2. 양방향 스트리밍 가능
3. 메시지 큐
    1. 병렬로 처리할 경우, 메시지 순서 보장이 어려움
4. 이벤트 기반 통신 (pub / sub)

우리의 서비스는 낮은 레이턴시와 높은 성능을 필요로 하므로 서비스간 통신 프로토콜로 `gRPC`와 `이벤트 기반 통신`이 적합합니다. 

# gRPC

gRPC는 **고성능의 서비스 간 통신**을 위해 개발된 프로토콜로, **구글**이 개발하고 관리하는 **원격 프로시저 호출(Remote Procedure Call, RPC)** 시스템입니다.

이를 통해 마이크로서비스와 같은 분산 시스템 환경에서 **다양한 서비스들이 빠르고 효율적으로 통신**할 수 있습니다.

gRPC는 주로 **고속 데이터 처리**, **낮은 지연 시간**, 그리고 **양방향 스트리밍**이 필요한 애플리케이션에서 많이 사용됩니다.

### gRPC의 주요 특징

1. **HTTP/2 기반 통신**
    - gRPC는 HTTP/2를 사용하여 데이터를 전송합니다. HTTP/2는 기존의 HTTP/1.1에 비해 **빠른 데이터 전송과 낮은 지연 시간**을 제공하고, **멀티플렉싱** 기능을 통해 한 연결에서 여러 요청을 동시에 처리할 수 있습니다. 이를 통해 데이터가 빠르게 전달될 수 있어 고성능이 필요한 상황에 적합합니다.
2. **Protocol Buffers (프로토콜 버퍼)**
    - gRPC는 **Protocol Buffers**(줄여서 **proto3**)라는 데이터를 효율적으로 직렬화하는 방식을 사용합니다. Protocol Buffers는 `데이터를 바이너리 형태로 전송하여 텍스트 기반인 JSON이나 XML보다 전송 속도가 빠르고, 메시지 크기가 작아져서 네트워크 성능이 향상`됩니다.
        - **`데이터의 크기가 줄어드는 만큼 클라우드 비용 절감 효과가 기대됩니다.`**
    - 개발자는 `.proto` 파일을 통해 데이터를 정의하고, gRPC는 이 파일을 바탕으로 클라이언트와 서버 코드를 자동으로 생성합니다.
3. **다양한 통신 패턴 지원**
    - **Unary(단일 요청-응답)**
    - **서버 스트리밍(Server Streaming)**
    - **클라이언트 스트리밍(Client Streaming)**
    - **양방향 스트리밍(Bidirectional Streaming)**
4. **다양한 언어 지원**
    - gRPC는 여러 언어를 지원하여 Python, JavaScript, Java, C++, Go, Ruby 등 다양한 언어 간의 상호운용성을 가능하게 합니다. 따라서 각기 다른 언어로 작성된 서비스들이 gRPC를 통해 쉽게 통신할 수 있습니다.

### gRPC의 장점과 단점

**장점**

- **빠른 성능**: HTTP/2와 Protocol Buffers를 통해 낮은 지연 시간과 빠른 데이터 전송을 제공합니다.
- **다양한 통신 방식**: 양방향 스트리밍과 같은 실시간 통신을 지원하여 다양한 상황에 적용할 수 있습니다.
- **자동화된 코드 생성**: Protocol Buffers를 사용해 gRPC 클라이언트와 서버 코드를 자동으로 생성하여 개발 속도를 높입니다.

**단점**

- **브라우저 환경 제약**: gRPC는 HTTP/2를 사용하여 브라우저에서 바로 사용할 수 없습니다. 대신 gRPC-Web을 통해 프록시를 사용해야 합니다.
- **복잡한 설정**: REST API보다 설정이 다소 복잡하여 처음 사용하는 경우 학습 곡선이 있을 수 있습니다.

### 활용 예시

### ncp가 대신 구현해주진 않는다.

ncp가 개발자 대신 gRPC를 구현해주진 않습니다. 대신 NCP는 gRPC 서비스를 호스팅하고 실행할 수 있는 인프라를 제공합니다. 

### 시나리오01. 매수 주문(Transaction) → 잔고 확인(Asset)

유저의 매수 주문을 확정 짓기 위해서는 유저의 잔고에 주문에 해당하는 만큼의 원화가 있어야 합니다.

따라서 매수 주문 요청을 받은 Transaction server는 Asset server로부터 유저의 잔액(available balance)에 대한 정보를 받아와야만 주문을 접수할 수 있습니다.

여기서 gRPC를 사용하면 Transaction server가 직접 asset server의 함수를 실행시켜 asset DB로부터 정보를 받아올 수 있습니다. 직접 함수나 프로시저를 실행시킨다는 면에서 이벤트 기반 통신보다 coupling이 높습니다.

또한 통신이나 call 방식에 신경쓰지 않고 서버의 자원을 내 것처럼 사용할 수 있습니다. IDL(Interface Definication Language) 기반으로 다양한 언어를 가진 환경에서도 쉽게 확장이 가능하며, 인터페이스 협업에도 용이하다는 장점이 있습니다.

Transaction server가 asset server의 자원에 접근하는 것이므로 전자가 client, 후자가 server로 지칭하겠습니다.

client가 userId로 server의 checkBalance 메서드를 호출하여 해당 유저의 balance을 받아오는 과정을 구현해보겠습니다.

✅ 이 글을 읽고 나면, nestjs에서 gRPC 서버와 클라이언트에 어떤 설정이 필요한지 이해할 수 있습니다.

### Nestjs로 gRPC 서버 구현하기

gRPC를 구현하기 위해서는 직접 개발자가 구현해주어야 합니다. 앞서 이야기 했듯 ncp가 구현해주진 않기 때문입니다.

### 1. proto 파일 작성

.proto 파일로 서버와 클라이언트 간에 오가는 데이터의 인테페이스를 정의할 수 있습니다. 이 파일로 gRPC가 제공하는 메서드와 데이터의 구조를 정의하고 gRPC가 서버와 클라이언트 코드를 자동으로 생성할 수 있게 도와줍니다.
(원래는 컴파일 과정을 거쳐야 하지만 nestjs의 패키지로 해당 과정을 생략합니다)

```jsx
syntax = "proto3";

package asset;

service AssetService {
  rpc CheckBalance(CheckBalanceRequest) returns (CheckBalanceResponse);
}

message CheckBalanceRequest {
  string userId = 1;
}

message CheckBalanceResponse {
  double balance = 1;
}

```

⚠️ 주의!
     syntax의 default값은 “proto2”으로 js을 지원하지 않습니다. “proto3”을 꼭 명시해야 합니다
     server와 client는 동일한 proto 파일을 공유해야 합니다.
     패키지 이름, 서비스 이름, 메서드 이름 그리고 데이터의 타입은 동일하게 설정해야 합니다.

- **Service 정의**: `AssetService`라는 gRPC 서비스를 정의하고, `CheckBalance`라는 메서드를 포함합니다.
- **메시지 정의**: 요청 메시지인 `CheckBalanceRequest`와 응답 메시지인 `CheckBalanceResponse`를 정의합니다. `CheckBalanceRequest`는 `userId`를 포함하고, `CheckBalanceResponse`는 `balance` 필드를 포함합니다.

CI/CD 파이프라인에 연동시켜 서비스들이 변경된 스키마에 맞춰 코드를 자동 생성할 수 있도록 할 수 있습니다.

앞서 얘기했듯 NestJS에서 gRPC와 `@grpc/proto-loader`를 사용하는 경우, **proto 파일을 런타임에 동적으로 로드**하기 때문에 별도의 컴파일 과정이 필요하지 않습니다.

### 2. NestJS 프로젝트에 gRPC 패키지 설치

`서버와 클라이언트 모두`NestJS에서 gRPC를 사용하기 위해 필요한 패키지를 설치합니다.

```bash
npm install @nestjs/microservices @grpc/grpc-js @grpc/proto-loader
```

### 3. server에서 HTTP와 gRPC 서버를 동시에 운영하자

서버는 HTTP와 gRPC 서버를 동시에 운영해야 합니다. `main.ts` 에서 gRPC 서버를 마이크로서비스로 추가해 HTTP 일반 서비스와 동시에 운영할 수 있습니다.

⚠️ 주의!
     여기선 DB 대신에 `balance.json` 파일에 유저들의 자산이 저장되어 있다고 가정했습니다.

### 3-0. balance.json 생성 (생략 가능)

```json
{
  "users": [
    { "userId": "1", "balance": 1000.50 },
    { "userId": "2", "balance": 250.00 }
  ]
}

```

### 3-1. gRPC 설정 및 `AppModule` 구성

### `app.module.ts` 설정

`balance.proto` 파일을 기반으로 gRPC 서버를 설정합니다.

```tsx
import { Module } from '@nestjs/common';
import { join } from 'path';
import { AssetService } from './asset/asset.service';
import { AssetController } from './asset/asset.controller';

@Module({
  imports: [],
  controllers: [AssetController],
  providers: [AssetService],
})
export class AppModule {
  static grpcOptions = {
    transport: Transport.GRPC,
    options: {
      package: 'asset', // proto 파일에서 선언된 패키지 이름!
      protoPath: join(__dirname, './asset/balance.proto'),
      url: '0.0.0.0:5001',
    },
  };
}

```

### 3-2. gRPC 서비스 구현 (`asset.service.ts`)

`balance.json`에서 데이터를 읽고, 사용자 잔액을 조회하는 메서드를 구현합니다.

```tsx
import { Injectable } from '@nestjs/common';
import * as fs from 'fs';

@Injectable()
export class AssetService {
  private readonly balances: { userId: string; balance: number }[] = [];

  constructor() {
    this.loadBalances();
  }

  loadBalances() {
    const data = fs.readFileSync('balance.json', 'utf-8');
    this.balances = JSON.parse(data).users;
  }

  checkBalance(data: { userId: string }): { balance: number } {
    const user = this.balances.find((user) => user.userId === data.userId);
    return { balance: user ? user.balance : 0 };
  }
}

```

### 3-3. gRPC 컨트롤러 설정 (`asset.controller.ts`)

컨트롤러에서 `@GrpcMethod` 데코레이터를 사용해 `CheckBalance` 메서드를 정의합니다.

```tsx
import { Controller } from '@nestjs/common';
import { GrpcMethod } from '@nestjs/microservices';
import { AssetService } from './asset.service';

@Controller()
export class AssetController {
  constructor(private readonly assetService: AssetService) {}

  @GrpcMethod('AssetService', 'CheckBalance') // proto에 명시된 (서비스이름, 메서드이름)
  checkBalance(data: { userId: string }): { balance: number } {
    return this.assetService.checkBalance(data);
  }
}

```

⚠️ 주의!
     @GrpcMethod 데코레이터로 .proto에 명시된 인터페이스 메서드를 정의합니다.
     .proto의 메서드 이름과 파라미터 타입이 일치해야 합니다. 단, 파라미터의 이름은 달라도 됩니다.

### 3-4. `main.ts`에서 HTTP와 gRPC 서버 동시 실행 설정

`main.ts`에서 HTTP와 gRPC 서버를 모두 실행하도록 설정합니다.

```tsx
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';
import { Transport } from '@nestjs/microservices';
import { join } from 'path';

async function bootstrap() {
  // HTTP 서버 생성
  const app = await NestFactory.create(AppModule);
  await app.listen(3000);

  // gRPC 서버 생성
  const grpcApp = await NestFactory.createMicroservice(AppModule, {
    transport: Transport.GRPC,
    options: {
      package: 'asset', // proto 파일에서 선언된 패키지 이름!
      protoPath: join(__dirname, './asset/balance.proto'), // .proto file 경로
      url: 'localhost:5001', // gRPC 서버 주소
    },
  });
  await grpcApp.listen();
}
bootstrap();

```

이 설정을 완료하면 NestJS 서버는 다음과 같이 동작합니다:

- **HTTP 서버**는 3000번 포트에서 요청을 받습니다.
- **gRPC 서버**는 5001번 포트에서 `CheckBalance` RPC를 처리합니다.

### 4. client에 HTTP 요청을 날려 server의 자원을 받아와보자

### 4-1. gRPC 클라이언트 모듈 설정 (`app.module.ts`)

NestJS의 `ClientsModule`을 사용하여 gRPC 클라이언트를 설정합니다. 이 모듈을 통해 서버와 통신할 수 있습니다.

```tsx
import { Module } from '@nestjs/common';
import { ClientsModule, Transport } from '@nestjs/microservices';
import { join } from 'path';
import { AppService } from './app.service';
import { AppController } from './app.controller';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'ASSET_PACKAGE',
        transport: Transport.GRPC,
        options: {
          package: 'asset', // proto 파일의 package 이름
          protoPath: join(__dirname, './balance.proto'), // proto 파일 경로
          url: 'localhost:5001', // gRPC 서버 주소
        },
      },
    ]),
  ],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}

```

### 4-2. 클라이언트 서비스 구현 (`app.service.ts`)

이 서비스에서는 서버의 `CheckBalance` 메서드를 호출합니다. `ClientGrpc`를 사용해 서버의 gRPC 메서드에 접근합니다.

```tsx
import { Inject, Injectable, OnModuleInit } from '@nestjs/common';
import { ClientGrpc } from '@nestjs/microservices';
import { Observable } from 'rxjs';

interface AssetService {
  checkBalance(data: { userId: string }): Observable<{ balance: number }>;
}

@Injectable()
export class AppService implements OnModuleInit {
  private assetService: AssetService;

  constructor(@Inject('ASSET_PACKAGE') private readonly client: ClientGrpc) {}

  onModuleInit() {
    // 서버의 AssetService를 가져와 assetService 인스턴스로 설정
    this.assetService = this.client.getService<AssetService>('AssetService');
  }

  // 서버의 checkBalance 메서드를 호출하는 함수
  checkBalance(userId: string): Observable<{ balance: number }> {
    return this.assetService.checkBalance({ userId });
  }
}

```

### 4-3. HTTP 요청을 통해 gRPC 호출을 전달하는 컨트롤러 설정 (`app.controller.ts`)

HTTP 요청을 받아 gRPC 서버의 `CheckBalance` 메서드를 호출합니다. 이렇게 하면 클라이언트는 HTTP를 통해 잔액 확인 요청을 보낼 수 있고, 서버와는 gRPC로 통신하게 됩니다.

```tsx
import { Controller, Get, Query } from '@nestjs/common';
import { AppService } from './app.service';
import { Observable } from 'rxjs';

@Controller()
export class AppController {
  constructor(private readonly appService: AppService) {}

  @Get('check-balance')
  checkBalance(@Query('userId') userId: string): Observable<{ balance: number }> {
    return this.appService.checkBalance(userId);
  }
}

```

### 4-4. 클라이언트 애플리케이션 실행 (`main.ts`)

NestJS 클라이언트 서버를 실행하여 HTTP 요청을 통해 gRPC 서버에 잔액 조회 요청을 보냅니다.

```tsx
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  await app.listen(3000); // 클라이언트 HTTP 서버 포트
}
bootstrap();

```

### 사용 예시

이제 클라이언트에서 HTTP 요청을 통해 gRPC 서버로 잔액 요청을 보낼 수 있습니다.

- **요청 예시**: `http://localhost:3000/check-balance?userId=1`
- **응답 예시**:
    
    ```json
    {
      "balance": 1000.50
    }
    ```
    

이 구성으로 클라이언트가 HTTP 요청을 통해 서버의 gRPC 메서드를 호출하고, gRPC를 통해 잔액 정보를 받는 구조가 완성됩니다.

## Reference

⭐️ [ [네이버클라우드 기술&경험] 시대의 흐름, gRPC 깊게 파고들기 #1 ](https://blog.naver.com/n_cloudplatform/221751268831)

[ [네이버클라우드 기술&경험] 시대의 흐름, gRPC 깊게 파고들기 #2 ](https://blog.naver.com/n_cloudplatform/221751405158)

[블로그 자료](https://mclub4.tistory.com/47)

[블로그 자료](https://docs.nestjs.com/microservices/grpc)