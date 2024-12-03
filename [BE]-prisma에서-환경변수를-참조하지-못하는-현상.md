## ⚡ 문제가 뭐였나요?

- 문제 상황: prisma에서 환경변수를 참조하지 못하는 현상

---

## 🔍 문제 원인

- 원인 분석: nest 프로젝트에서 env파일에 대한 설정을 해주지 않고 env 파일을 통해 환경변수 로드를 하려고 했음
- 시도해본 것들:
    1. 각 서비스의 Module에서 ConfigModule 설정
    2. 각 서비스 폴더에 .env파일 작성,
    3. 최상위 폴더(/BE)에 .env 작성

---

## ✨ 해결 방법

- ConfigModule을 통해 .env 파일을 Load
- 모든 서비스에서 공용으로 Load하게 될 PrismaModule 에서 .env를 Load할 수 있도록 개선
- + 실제 서비스에서는 .env파일을 통해 환경변수를 로드하지 않음 (개발 환경에서 사용)
```jsx
@Global()
@Module({
  imports: [
    ConfigModule.forRoot({
      envFilePath: '.env',
      isGlobal: true,
    }),
  ],
  providers: [PrismaService],
  exports: [PrismaService],
})
export class PrismaModule {}

```