<details>
<summary>
<h1> Recommand Rules <h1>
</summary>

## 타입 검사가 필요한 규칙

### @typescript-eslint/await-thenable

- Promise가 아닌 값에 대해 await 사용을 방지합니다.
- 잘못된 비동기 작업 사용을 예방합니다.

### @typescript-eslint/no-floating-promises

- Promise 반환값을 적절히 처리하도록 강제합니다.
- await, .catch(), 또는 Promise 체이닝이 필요합니다.

### @typescript-eslint/no-for-in-array

- Array에 대해 for-in 루프 사용을 금지합니다.
- 대신 for-of나 Array 메서드 사용을 권장합니다.

### @typescript-eslint/no-misused-promises

- Promise를 조건문에서 잘못 사용하는 것을 방지합니다.
- Promise 결과값이 아닌 Promise 자체를 조건으로 사용하는 실수를 예방합니다.

### @typescript-eslint/no-unnecessary-type-assertion

- 불필요한 타입 단언(type assertion)을 제거합니다.
- 코드의 가독성과 유지보수성을 향상시킵니다.

### @typescript-eslint/no-unsafe-argument

- any 타입의 값을 함수 인자로 전달하는 것을 방지합니다.

### @typescript-eslint/no-unsafe-assignment

- any 타입 값의 할당을 방지합니다.

### @typescript-eslint/no-unsafe-call

- any 타입의 값을 함수처럼 호출하는 것을 방지합니다.

### @typescript-eslint/no-unsafe-member-access

- any 타입 값의 속성에 접근하는 것을 방지합니다.

### @typescript-eslint/no-unsafe-return

- any 타입의 값을 반환하는 것을 방지합니다.

### @typescript-eslint/restrict-plus-operands

- 
    - 연산자 사용 시 피연산자의 타입을 제한합니다.
- 의도치 않은 타입 변환을 방지합니다.

### @typescript-eslint/restrict-template-expressions

- 템플릿 리터럴에서 사용되는 값의 타입을 제한합니다.

### @typescript-eslint/unbound-method

- 클래스 메서드를 참조할 때 바인딩 문제를 방지합니다.

## 문법 검사 규칙

### @typescript-eslint/adjacent-overload-signatures

- 오버로드된 멤버들을 함께 그룹화하도록 합니다.

### @typescript-eslint/ban-ts-comment

- 특정 TS 주석(// @ts-ignore 등)의 사용을 제한합니다.

### @typescript-eslint/ban-types

- 특정 타입 사용을 금지합니다(예: Object, Function).
- 대신 더 구체적인 타입 사용을 권장합니다.

### @typescript-eslint/no-array-constructor

- Array 생성자를 사용한 배열 생성을 제한합니다.
- 배열 리터럴 사용을 권장합니다.

### @typescript-eslint/no-empty-interface

- 빈 인터페이스 선언을 방지합니다.

### @typescript-eslint/no-explicit-any

- any 타입의 명시적 사용을 방지합니다.

### @typescript-eslint/no-extra-non-null-assertion

- 불필요한 이중 non-null 단언(!!)을 방지합니다.

### @typescript-eslint/no-inferrable-types

- 쉽게 추론 가능한 타입의 명시적 선언을 방지합니다.

### @typescript-eslint/no-misused-new

- new와 constructor를 잘못 사용하는 것을 방지합니다.

### @typescript-eslint/no-namespace

- namespace와 module 문법 사용을 제한합니다.
- ES modules 사용을 권장합니다.

### @typescript-eslint/no-non-null-asserted-optional-chain

- 옵셔널 체이닝 후 non-null 단언 사용을 방지합니다.

### @typescript-eslint/no-this-alias

- this의 별칭 생성을 제한합니다.

### @typescript-eslint/no-var-requires

- require 문을 이용한 임포트를 방지합니다.
- import 문 사용을 권장합니다.

### @typescript-eslint/prefer-as-const

- 리터럴 타입에서 as const 사용을 권장합니다.

### @typescript-eslint/prefer-namespace-keyword

- module 키워드 대신 namespace 사용을 권장합니다.

### @typescript-eslint/triple-slash-reference

- 트리플 슬래시 디렉티브 사용을 제한합니다.
</details>

# How to use

### 1. 필수 패키지 설치

```bash
npm install --save-dev eslint prettier eslint-config-prettier eslint-plugin-prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin
```

### 2. .eslintrc.js와 .prettierrc 파일 작성

### 💡 .**eslintrc.js**

```jsx
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: 'tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint/eslint-plugin'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  root: true,
  env: {
    node: true,
    jest: true,
  },
  ignorePatterns: ['.eslintrc.js'],
  rules: {
    '@typescript-eslint/interface-name-prefix': 'off',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-explicit-any': 'off',
  },
};
```

### 💡 **.prettierrc**

```jsx
{
  "singleQuote": true,                
  "trailingComma": "all",             
  "printWidth": 100,                  
  "tabWidth": 2,                      
  "semi": true,                       
  "bracketSpacing": true,             
  "arrowParens": "always",            
  "endOfLine": "lf",                  
  "useTabs": false,                   
  "overrides": [                      
    {
      "files": "*.{ts,tsx}",          
      "options": {
        "parser": "typescript"         
      }
    },
    {
      "files": "*.decorator.ts",      
      "options": {
        "printWidth": 120             
      }
    },
    {
      "files": "*.dto.ts",           
      "options": {
        "printWidth": 80              
      }
    }
  ]
}
```

### 3. package.json / scripts 수정해도 되고 안해도 됩니다

```jsx
"scripts": {
    "lint": "eslint \"{src,test}/**/*.ts\" --fix",
  }
```

### 4. git Hooks 🐶

- 커밋 작성 이전에 다음 항목을 검사합니다.
    - 스테이징된 파일을 대상으로 lint 실행
    - 커밋 메시지 컨벤션 검사

```bash
npm install --save-dev husky
```

### 4-1. Lint Before Commit

```bash
# husky와 lint-staged 설치
npm install --save-dev lint-staged

# husky 초기화
npx husky init
```

```jsx
// package.json에 추가 
{
  "lint-staged": {
    "*.ts": [
      "eslint --fix"
    ]
  },
  "scripts": {
    "prepare": "husky init"
  }
}
```

```bash
# husky hook 추가
# 커밋 이전에 스테이징된 파일들을 개상으로 검사합니다.
echo "npx lint-staged" > .husky/pre-commit
```

### 4-2. 커밋 메시지 컨벤션 검사

.husky/commit-msg-check.js 파일을 아래와 같이 작성합니다.  

```jsx
// .husky/commit-msg-check.js
const fs = require('fs');

const msgPath = process.env.HUSKY_GIT_PARAMS || '.git/COMMIT_EDITMSG';
const message = fs.readFileSync(msgPath, 'utf-8').trim();

const commitMessageRegex = /^(📝Docs|♻️Refactor|✨Feat|🐛Fix|⚡️Improve|🛠️Update)/;

if (!commitMessageRegex.test(message)) {
  console.error(`
    ⛔️ 커밋 메시지 규칙을 지켜주세요!
    - 사용 가능한 이모지와 텍스트 매핑:
      📝Docs: 문서 추가, 삭제, 수정
      ♻️Refactor: 코드 리팩토링
      ✨Feat: 새로운 기능 추가
      🐛Fix: 예상치 못한 버그 수정
      ⚡️Improve: 기존 기능 향상 (기능적)
      🛠️Update: 기존 기능 개선 (코드 품질)
    - 예시: "📝 Docs: 문서 추가"
  `);
  process.exit(1);
}
```

```bash
# commit-msg 훅 추가
echo "node .husky/commit-msg-check.js" > .husky/commit-msg
```

```bash
git commit -m "✨Feat: 사용자 로그인 기능 추가"     # 승인됨
git commit -m "🚀Start: 프로젝트 초기화"            # 거부됨 (정의되지 않은 타입)
```

# ESLint

nests default eslintrc.js

```jsx
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: 'tsconfig.json',
    tsconfigRootDir: __dirname,
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint/eslint-plugin'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:prettier/recommended',
  ],
  root: true,
  env: {
    node: true,
    jest: true,
  },
  ignorePatterns: ['.eslintrc.js'],
  rules: {
    '@typescript-eslint/interface-name-prefix': 'off',
    '@typescript-eslint/explicit-function-return-type': 'off',
    '@typescript-eslint/explicit-module-boundary-types': 'off',
    '@typescript-eslint/no-explicit-any': 'off',
  },
};

```

- ESLint는 기본적으로 js파일에만 적용됨. parser와 plugin을 명시해 TS을 지원하도록 함
- **extends는** ESLint의 설정을 확장 또는 다른 규칙 세트를 가져와 사용, 미리 정의된 규칙 세트를 가져옴
    - 여기서 `plugin:@typescript-eslint/recommended` 최소한의 best-practice에 해당하는 규칙을 가져옴
    - `'plugin:prettier/recommended',` 는 Prettier와 ESLint 간의 충돌을 해결
        - Prettier는 코드 포멧팅에 중점을 두고, ESLint는 코드 품질 검사에 중점을 두지만
        - 둘 다 코드 스타일과 관련된 규칙을 갖고 있어 충돌이 일어날 수 있음
        - ESLint가 Prettier의 규칙도 함께 검사함
        - → ESLint의 스타일 관련 규칙을 비활성화하고, 스타일 규칙은 Prettier가 처리하도록 함
        - 쉽게 말해 우선순위 Prettier > ESLint
    - 만약 우리가 많은 회사가 그러하듯, Airbnb의 규칙 + 우리만의 규칙으로 구성하고 싶다면
    
    ```jsx
    npm i -D eslint-config-airbnb eslint-config-airbnb-typescript
    // eslintrc.js
    extends: [
        'airbnb-base',
        'airbnb-typescript/base',
        'plugin:@typescript-eslint/recommended',
        'plugin:prettier/recommended',
      ]
    ```
    
- **rule에서는 규칙의 (비)활성화, 오류 수준을 조정할 수 있음**
    - **예로 Airbnb의 규칙 중 마음에 안드는 규칙은 비활성화 할 수 있다는 뜻**

# Prettier

- ESLint가 코드 품질과 구조를 검사하는 거라면 Prettier는 코드 포멧 스타일(줄 바꿈, 들여쓰기, 세메콜론, 따옴표 스타일)을 자동화함
- 코드에 형식에만 집중
- .prettierrc 파일을 수정해 설정할 수 있음

```jsx
{
  "tabWidth": 2,                // 들여쓰기를 2칸으로 설정
  "useTabs": false,             // 탭 대신 스페이스 사용
  "semi": true,                 // 명령문 끝에 세미콜론 추가
  "singleQuote": true,          // 문자열에 홑따옴표 사용
  "trailingComma": "all",       // 여러 줄 객체나 배열에 마지막 쉼표 추가
  "bracketSpacing": true,       // 객체 리터럴 중괄호 안에 공백 추가
  "arrowParens": "avoid",       // 인자가 하나인 화살표 함수에서 괄호 생략
  "endOfLine": "auto"           // OS에 따라 줄바꿈 방식 자동 설정
}
```

# 그래서 nestjs의 best-practice는?

> 결론 : 없다.
> 

TS의 코드 스타일에 대한 best practice는 존재하지만 nestjs에만 특화된 ESLInt best-practice는 존재하지 않는다.

단, nestjs특화 ESLint 플러그인이 존재.

### nestjs 특화 플러그인

💡 `@darraghor/eslint-plugin-nestjs-typed`

- npm에서 nestjs ESLint 관련 **가장 popular한 플러그인**, 버전 업데이트도 주기적으로 이뤄짐
- eslint 9은 미지원
- 기능
    1. 의존성 주입 문제 감지
    2. 일반적인 NestJS 관련 버그 방지
    3. OpenAPI / Swagger와 같은 API 문서 자동화 관련 데코레이터 사용 검사

https://www.npmjs.com/package/@darraghor/eslint-plugin-nestjs-typed?activeTab=readme

![스크린샷 2024-11-05 오전 1.27.40.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/28495c90-fb3b-46d8-be02-ea6455ef1fa2/afac487a-b1ad-483e-ae5b-9ebd0b8fe190/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2024-11-05_%E1%84%8B%E1%85%A9%E1%84%8C%E1%85%A5%E1%86%AB_1.27.40.png)

💡 `@nestjs/eslint-plugin`

nest팀에서 만든 nest아키텍쳐 중심의 룰

마지막 업데이트가 6년전… 관리가 안되는듯   

https://www.npmjs.com/package/eslint-plugin-nestjs    

# 결론

- 사실상 nestjs가 기본적으로 정해주는 건 TS를 쓸 때 기본적으로 사용하는 룰들임
    
    → nestjs를 써서 ESLint와 Prettier을 설정하는 비용을 줄인다 ← X
    
    → nestjs에 TS을 사용할 때 쓰는 기본적인 룰들이 포함되더라 ← O
    

## ESLint을 결정해봐요

- `'plugin:@typescript-eslint/recommended',` …(nestjs default값들)은 TS의 기본적인 best-practice가 담겨 있으므로 깔고 감
- **Option01) 널리 쓰이는 정해진 룰 + 약간의 수정**
    - Google이나 Airbnb 플러그인을 끌어다 씀
        - 장점 : 현업에서 널리 쓰이는 룰을 경험할 수 있음
        - 단점 : 룰이 엄격하고 복잡해 러닝커브가 존재, import 관련 룰만 해도 10개, too strict하다는 의견 다수
            - Airbnb의 import 관련 룰
                - **`import/no-unresolved`**: 존재하지 않는 모듈을 임포트하지 않도록 합니다.
                - **`import/named`**: 명명된 모듈 임포트를 검사하여, 정확한 이름으로 임포트되었는지 확인합니다.
                - **`import/default`**: 기본 임포트를 검사하여, 모듈이 `default` 내보내기를 제공하지 않으면 오류를 발생시킵니다.
                - **`import/namespace`**: `as` 구문을 통해 네임스페이스를 임포트할 때 유효성을 검사합니다.
                - **`import/no-absolute-path`**: 절대 경로를 통한 임포트를 금지하여, 상대 경로 사용을 권장합니다.
                - **`import/no-dynamic-require`**: `require`에서 동적 모듈 경로를 사용하는 것을 금지합니다.
                - **`import/no-self-import`**: 모듈이 자기 자신을 임포트하는 것을 방지하여, 순환 참조 문제를 방지합니다.
                - **`import/order`**: 임포트 순서를 강제하여, 빌트인 모듈, 외부 모듈, 내부 모듈 순으로 정렬하도록 권장합니다.
                - **`import/newline-after-import`**: 임포트 후 한 줄 띄어쓰기를 강제하여 가독성을 높입니다.
                - **`import/no-duplicates`**: 동일한 모듈을 여러 번 임포트하지 않도록 방지합니다.
- **Option02) eslint/recommanded + 우리만의 룰**
    - 장점 : 러닝커브 down, 기본적인 TS의 best-practice만 학습
    - 단점 : TS을 쓰는 의미가 퇴색될 수 있음, 우리만의 룰이 충분하지 않을 경우, 코드 품질이 작성자에 따라 달라질 수 있음

개인적으로 : Option02 +  `@darraghor/eslint-plugin-nestjs-typed`

다른 분들 의견은 어떠신지 궁금합니다.

## .prettierrc

```jsx
{
  "singleQuote": true,                // 작은따옴표 사용 (NestJS 기본 스타일, 키보드 입력 효율성)
  "trailingComma": "all",             // 객체/배열의 마지막 요소에 쉼표 추가 (git diff 가독성 향상)
  "printWidth": 100,                  // 한 줄 최대 길이 (NestJS 데코레이터와 타입 정의 고려)
  "tabWidth": 2,                      // 들여쓰기 공백 수 (NestJS 공식 문서 스타일)
  "semi": true,                       // 문장 끝 세미콜론 사용 (TypeScript ASI 문제 방지)
  "bracketSpacing": true,             // 객체 리터럴 중괄호 주위 공백 추가 (가독성)
  "arrowParens": "always",            // 화살표 함수 매개변수 항상 괄호 사용 (일관성)
  "endOfLine": "lf",                  // 줄바꿈 문자 통일 (크로스 플랫폼 호환성)
  "useTabs": false,                   // 탭 대신 공백 사용 (에디터 간 일관성)
  "overrides": [                      // 파일 유형별 특별 설정
    {
      "files": "*.{ts,tsx}",          // TypeScript 파일 대상
      "options": {
        "parser": "typescript"         // TypeScript 파서 사용
      }
    },
    {
      "files": "*.decorator.ts",      // 데코레이터 파일 대상
      "options": {
        "printWidth": 120             // 데코레이터는 더 긴 줄 길이 허용
      }
    },
    {
      "files": "*.dto.ts",           // DTO 파일 대상
      "options": {
        "printWidth": 80              // DTO는 더 짧은 줄 길이로 가독성 향상
      }
    }
  ]
}
```

# Reference

https://kyungyeon.dev/posts/99/

https://parkyounghwan.github.io/2019/06/29/javascript/style-guide/

https://ohgyun.com/m/609?category=197866