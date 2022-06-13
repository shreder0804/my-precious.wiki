### Commit
커밋 메시지 규칙
  - 제목과 본문을 한 칸 띄우기하여 빈 행으로 구분
  - 제목을 50글자 내로 제한
  - 제목 첫글자는 대문자로 작성
  - 제목 끝에 마침표 넣지 않기
  - 제목은 명령문 사용, 과거형 사용 금지
  - 본문의 각 행은 72글자 내로 제한
  - 어떻게 보다는 무엇과 왜를 설명
  - 오타 수정 = `Fix typo`

커밋 메시지 구조
```
<필수사항>
type(타입) : title(제목)

<선택사항>
body(본문)

Resolves : #issue, ...(해결한 이슈)

See also : #issue, ...(참고 이슈)
```

커밋 메시지 예시
```
Fix : 랜딩 페이지 레이아웃 수정

모바일에 맞춰 랜딩 페이지 레이아웃을 반응형으로 수정함

Resolves: #116

See also : #32
```

### Type Commit
|Type|Description|Note|
|------|---|---|
|FIX|올바르지 않은 동작을 수정||
|ADD|코드나 테스트, 예제, 문서 등의 추가||
|REMOVE|코드의 삭제||
|USE|특별히 무언가를 사용해 구현||
|REFACTOR|전면 수정||
|SIMPLIFY|복잡한 코드를 단순화||
|UPDATE|개정이나 버전 업데이트|Fix와는 달리 Update는 잘못된 것을 바로잡는 것이 아님|
|IMPROVE|호환성, 테스트 커버리지, 성능, 검증 기능, 접근성 등 향상||
|MAKE|기존 동작의 변경||
|IMPLEMENT|코드가 추가된 정도보다 더 주목할 만한 구현체를 완성|Add에 비해 더 큰 단위의 코드 추가에 사용|
|REVISE|문서의 개정||
|CORRECT|문법의 오류나 타입의 변경, 이름 변경||
|ENSURE|무엇이 확실하게 보장받는다는 것을 명시||
|PREVENT|특정한 처리를 못하게 방지||
|AVOID|특정한 처리를 못하게 회피|‘Prevent’는 못하게 막지만, ‘Avoid’는 회피|
|MOVE|코드의 이동||
|RENAME|이름 변경||
|ALLOW|허용 표현||
|VERIFY|검증 코드||
|SET|변수 값을 변경하는 등의 작은 수정||
|PASS|파라메터를 넘기는 처리||


## esLint / prettier 규칙
### ESLint : next/core-web-vitals를 따릅니다.
```json
//.eslintrc.json
{
  "env": {
    "browser": true,
    "es6": true,
    "jest": true,
    "node": true
  },
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "next",
    "next/core-web-vitals",
    "plugin:prettier/recommended"
  ],
  "plugins": ["react", "react-hooks", "@typescript-eslint", "prettier"],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaFeatures": {
      "jsx": true
    },
    "ecmaVersion": 12,
    "sourceType": "module"
  },
  "settings": {
    "react": {
      "version": "detect"
    }
  },
  "rules": {
    "prettier/prettier": [
      "error",
      {
        "endOfLine": "auto"
      }
    ]
  }
}
```

### Prettier 및 기타 규칙
- 오직 `single quote`만 사용
- `세미콜론` 허용
- 탭 사용 x
- space는 `두 칸`
- 여러 줄 사용 시, 후행 콤마 사용
- `80글자 이상` 자동 줄바꿈
- var 사용 금지
```json
//.prettierrc
{
  "singleQuote": true,
  "semi": true,
  "useTabs": false,
  "tabWidth": 2,
  "trailingComma": "all",
  "printWidth": 80
}

```


## 브랜치 이름 형식
|종류|사용패턴|특징|
|---|---|---|
|main|main|프로덕션 스냅샷 <br/> 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature/구현기능 이름 <br/> feature/login|dev에 병합|
|hotfix|hotfix/이슈번호 <br/> hotfix/#911|메인에 병합|

![](https://user-images.githubusercontent.com/69352020/173363619-c90b1953-1868-4d82-8527-5eadd03edfb4.PNG)


## PR 형식

- **코드 컨벤션 잘 지키기** 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋음
- **리뷰 가이드라인 잘 작성하기** 모든 코드 변경사항에는 의도가 필요함. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여야할 것임. 또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법임.
- **작업 중, 리뷰 가능 여부를 잘 명시할 것** 아직 코드를 작성 중일 때에는 \[WiP\] (Work in Progress)를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있음. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시할 것.


- PR 제목
```
[Client] / #88 / edit: readme
```
- PR 본문
- 아래 형식을 복사해 Github Pull Request 의 템플릿으로 지정 후 해당 본문은 삭제
```
### PR 타입(하나 이상의 PR 타입 선택)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능 추가

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 함. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플 API를 첨부할 수도 있음.
```


## Issue 형식 
- Issue 제목
```
[title] / body
```
- 아래 형식을 복사해 Github Issue 의 템플릿으로 지정 후 해당 본문은 삭제
```
### Issue 타입(하나 이상의 Issue 타입을 선택)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용
ex) Github 소셜 로그인 기능이 필요

### 예상 소요 시간
-[] `0.5h`
-[] `1h`
-[] `1.5h`
-[] `2h`
-[] `2.5h`
-[] `3h`

### 라벨
- 예상 소요 시간: `E: 1h`
- 그룹: `client`, `server`
- 긴급도: `High`, `Middle`, `Low`

```



## 변수 이름 - camelCase
- clientLogin

## CSS id, class 이름 - kebab-case
- client-login

## 파일 & 생성자, 컴포넌트 이름 - PascalCase
- ClientSide

## node & npm 버전 통일 
- Node v16.13.1 
- NPM 8.1.2