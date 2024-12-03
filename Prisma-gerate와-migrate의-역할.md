# **주요 차이점:**

- **`generate`는 애플리케이션 코드에서 사용할 데이터베이스 클라이언트를 생성**
- **`migrate`는 실제 데이터베이스 스키마를 변경하고 관리**

# prisma generate

`prisma generate` 명령어는:

1. Prisma 스키마를 기반으로 Prisma Client를 생성합니다
2. `node_modules/@prisma/client` 디렉토리에 타입-세이프한 데이터베이스 클라이언트를 생성합니다
3. 스키마에 정의된 모델들에 대한 TypeScript 타입 정의도 함께 생성합니다

## prisma migrate

`prisma migrate`는 데이터베이스 스키마를 변경하고 버전 관리하는 명령어입니다.
주요 서브 명령어들:

1. `prisma migrate dev`
    - 개발 환경에서 사용
    - 스키마 변경사항을 감지하고 마이그레이션 파일 생성
    - **데이터베이스에 변경사항 적용**
    - **Prisma Client를 자동으로 재생성**
    
    ```bash
    npx prisma migrate dev --name added_user_fields
    ```
    
2. `prisma migrate deploy`
    - 프로덕션 환경에서 사용
    - **보류 중인 마이그레이션을 데이터베이스에 적용**
    
    ```bash
    npx prisma migrate deploy
    ```
    
3. `prisma migrate reset`
    - **데이터베이스를 초기화**
    - **모든 테이블을 삭제하고 마이그레이션을 처음부터 다시 실행**
    
    ```bash
    npx prisma migrate reset
    ```