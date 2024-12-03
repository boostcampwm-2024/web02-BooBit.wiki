## ⚡ 문제가 뭐였나요?

### 1. eslint를 빌드 후 발생

eslint.config.js에서 에러가 발생하였다.

```tsx
Oops! Something went wrong! :(
> 
> ESLint: 8.45.0
> 
> TypeError: Key "plugins": Key "0": Expected an object.
> at Object.validate (/home/kris3579/personalProjects/mal-ranker/node_modules/eslint/lib/config/flat-config-schema.js:315:23)
> at ObjectSchema.validate (/home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/object-schema/src/object-schema.js:218:35)
> at /home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/object-schema/src/object-schema.js:171:18
> at Array.reduce (<anonymous>)
> at ObjectSchema.merge (/home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/object-schema/src/object-schema.js:169:24)
> at /home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/config-array/api.js:916:42
> at Array.reduce (<anonymous>)
> at FlatConfigArray.getConfig (/home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/config-array/api.js:915:39)
> at FlatConfigArray.isFileIgnored (/home/kris3579/personalProjects/mal-ranker/node_modules/@humanwhocodes/config-array/api.js:943:15)
> at /home/kris3579/personalProjects/mal-ranker/node_modules/eslint/lib/eslint/eslint-helpers.js:312:49
```

## 2. 1번을 해결한 후 발생

```tsx
  2:18  error  Unable to resolve path to module '../pages/Home'    import/no-unresolved
  3:20  error  Unable to resolve path to module '../pages/MyPage'  import/no-unresolved
  4:20  error  Unable to resolve path to module '../pages/SignIn'  import/no-unresolved
  5:20  error  Unable to resolve path to module '../pages/SignUp'  import/no-unresolved
```

---

## 🔍 문제 원인

- 원인 분석:
    1. 형식에 맞지 않는 플러그인 사용
        
        ```tsx
        extends: [
              js.configs.recommended,
              ...tseslint.configs.recommended,
              'plugin:import/errors', // import 관련 오류 체크
              'plugin:import/warnings', // import 관련 경고 체크
              'plugin:jsx-a11y/recommended', // 접근성 관련 규칙
              'plugin:react/recommended', // React 관련 규칙
            ],
        ```
        
    2. 경로 지정이 되어있지 않음

---

## ✨ 해결 방법

1. 플러그 인 형태로 사용
    
    ```tsx
    plugins: {
          'react-hooks': reactHooks,
          'react-refresh': reactRefresh,
          import: importPlugin,
          'jsx-a11y': jsxA11y,
          react: react,
          prettier,
        },
    ```
    
2. 확장차 추가
    
    ```tsx
    settings: {
          'import/resolver': {
            node: {
              extensions: ['.js', '.jsx', '.ts', '.tsx'], // 사용 중인 확장자를 모두 추가
            },
          },
        },
    ```
    

---

## 📚 참고한 자료

https://stackoverflow.com/questions/76707089/eslint-plugin-react-breaking-typeerror-key-plugins-key-0-expected-an-obj