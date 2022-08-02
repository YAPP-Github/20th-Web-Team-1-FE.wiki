## 파일 컨벤션

```text
// 하나의 컴포넌트 디렉터리 구성

ComponentA
  - index.tsx                   // 컴포넌트 파일
  - ComponentA.styled.ts        // 컴포넌트 스타일 파일
  - ComponentA.type.ts          // 컴포넌트 타입 파일
  - ComponentA`s Custom Hook 1  // 컴포넌트A 에서 필요한 커스텀훅 파일 1 (필요 시)
  - ...                         // 컴포넌트A 에서 필요한 커스텀훅 파일 N (필요 시)
```
+ global 하게 사용되는 Custom Hook 은 `hooks` 디렉터리에 위치할 것
+ 전역적인 상태(state)는 recoil store 를 통해 관리하고 컴포넌트(index.tsx)에서 직접적으로 사용

<br />

## 스타일링 컨벤션

> CSS in JS 컨셉에 맞게, 기본적으로 `Styled-Component` 를 적용

+ className 로 CSS 클래스를 통한 스타일링 사용 **불가능**
+ 그 외 선택자(가상클래스, 자식클래스)를 활용하는 것 **가능**
+ 요소 간 depth 가 깊을 경우, 적절히 컴포넌트화 할 것

<br />

## PR(Pull Request) & Commit 컨벤션

+ PR
  - PR 제목 작명
    ```text
    [#이슈번호] 키워드: 제목
    ```
  - Rule
    - PR 단위는 가능한 작은 단위로 분할하자.
    - 하나의 PR에 대해 하나의 Issue 를 매핑하자.(적합한지는 시도를 해봐야함)

+ Commit 
  - Commit 메시지 키워드
    ```text
    + Feat: XXX.
    + Fix: XXX.
    + Style: XXX.
    + Refactor: XXX.
    + ...
    ```

<br />

## Import 순서
> 같은 단계에서는 알파벳 순으로 정렬한다.

1. 라이브러리 ('react', 'react-query' 등)
2. 절대 경로 파일 ('@/components/...' 등)
3. 상대 경로 파일 ('./Component.styled.ts' 등)

<br />

## 🔊 참고
+ 개발 세션(2022.07.03) 때 이야기 된 컨벤션에 대해서만 작성되었습니다.
+ 커밋 메시지 컨벤션이나 PR 컨벤션과 같은 것도 확실하게 기재해놓는 것도 좋을 것 같습니다.