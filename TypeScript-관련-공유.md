- [TypeScript 핸드북](https://www.typescriptlang.org/ko/docs/handbook/intro.html)
- [Styled component props 넘기기 & 미디어쿼리](https://velog.io/@hwang-eunji/styled-component-typescript)
- [enum vs. const assertion](https://engineering.linecorp.com/ko/blog/typescript-enum-tree-shaking/)
- [useRef 사용 시 발생하는 Typescript 에러](https://driip.me/7126d5d5-1937-44a8-98ed-f9065a7c35b5)
- [리액트 이벤트 핸들러 타입](https://www.carlrippon.com/React-event-handlers-with-typescript/)
  - JSX 인라인 이벤트 핸들러 (ex. onClick, onChange, ...) → 타입 선언하지 않아도 됨
  - 이름이 있는 핸들러 (ex. handleClick, handleSubmit, ...) → 핸들러를 추가하는 HTML 요소 이벤트 속성에 hover해서 타입 알아내서 선언
  - 여러 HTML 요소에서 사용할 수 있는 이벤트 핸들러 → 이름이 있는 핸들러 타입 선언 방법 + 유니온 타입 선언
- [컴포넌트 점 표기법 시 타입 지정](https://code-masterjung.tistory.com/96)</summary>
  ```typescript
  // 상위컴포넌트.tsx
  import 하위컴포넌트 from "./하위컴포넌트";

  interface 상위컴포넌트Props {
    ...
  }

  typeof 상위컴포넌트구성Type = {
    하위컴포넌트이름 : typeof 하위컴포넌트;
  }

  const 상위컴포넌트: React.FC<상위컴포넌트Props> & 상위컴포넌트구성Type = ({...}) => { ... };

  상위컴포넌트.하위컴포넌트이름 = 하위컴포넌트;
  ```
  ```typescript
  // 예시 
  // Tab.tsx
  import TabItem from "./TabItem";

  interface TabInterface {
    ...
  }

  type TabCompositionType = {
    Item: typeof TabItem;
  };

  const Tab: React.FC<TabInterface> & TabCompositionType = ({...}) => { ... };

  Tab.Item = TabItem;
  ```