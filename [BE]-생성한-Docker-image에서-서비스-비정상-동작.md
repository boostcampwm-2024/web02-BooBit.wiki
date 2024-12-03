## ⚡ 문제가 뭐였나요?

- 문제 상황: DockerFile을 통해 생성된 이미지에서 @prisma/client가 정상적으로 참조되지 않는 현상
- 에러 메세지:
    - prisma generate를 수행하라는 메세지 발생

---

## 🔍 문제 원인

- 원인 분석:
    - nest build 시 webpack으로 빌드하더라도 node_module 폴더는 함께 묶이지 않음
    - 당연히 prisma 폴더도 함께 묶이지 않는다.
    
- 시도해본 것들:
    1. migrate, generate를 다양한 시점에서 수행해봄

---

## ✨ 해결 방법

```docker
# Copy built assets and Prisma generated files
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/apps/balance/prisma ./prisma
COPY --from=builder /app/node_modules ./node_modules
```

- builder stage에서 빌드 된 파일들 중 필요한 파일들을 production stage의 services 실행 위치로 copy 진행