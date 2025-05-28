
# 시작하며

현재 진행 중인 프로젝트에서 스타일링 방식을 선택하는 과정에서 팀 내에서 Tailwind CSS와 Styled-Components 중 어떤 도구를 사용하는 것이 더 적합한지에 대한 논의가 있었습니다.  
두 기술 모두 각각의 장점과 단점을 갖고 있기 때문에, 보다 명확한 이해와 선택을 돕기 위해 아래와 같은 비교 문서를 작성하게 되었습니다.

이 문서는 각 도구의 개념, 개발 생산성, 성능, 스타일 관리 방식, 실제 코드 예시, 그리고 선택 기준 등을 정리한 자료입니다. 팀 내 스타일 가이드를 정의하거나 개인적으로 선택 기준을 세우는 데 참고 자료로 활용하시면 좋습니다.


## 개념

| 항목 | Tailwind CSS | Styled-Components |
|------|--------------|-------------------|
| 정의 | 유틸리티 클래스 기반의 CSS 프레임워크 | CSS-in-JS 방식의 스타일링 라이브러리 |
| 방식 | HTML 클래스에 직접 유틸리티 클래스를 작성 | JavaScript 파일 안에서 컴포넌트 단위로 CSS 작성 |
| 구성 | 클래스 조합으로 빠른 스타일링 가능 | 컴포넌트별로 스타일 캡슐화 가능 |

---

## 개발 생산성

| 항목 | Tailwind CSS | Styled-Components |
|------|--------------|-------------------|
| 개발 속도 | 빠름 (미리 정의된 클래스 사용) | 느릴 수 있음 (직접 스타일 작성 필요) |
| 재사용성 | 클래스 재사용 위주 | 컴포넌트 단위 재사용 용이 |
| 유지보수 | 클래스가 길어지면 가독성 저하 | 컴포넌트화로 구조적 유지보수 용이 |
| 자동완성 지원 | 일부 IDE에서 Tailwind 플러그인 필요 | JS 기반이라 대부분 에디터에서 기본 지원 |

---

## 퍼포먼스

| 항목 | Tailwind CSS | Styled-Components |
|------|--------------|-------------------|
| 번들 크기 | PurgeCSS로 불필요한 CSS 제거 가능 | 런타임에 CSS 생성 → 번들 크기 증가 가능성 |
| 렌더링 성능 | 미리 빌드된 CSS를 사용 → 빠름 | JS에서 CSS 생성 → 렌더링에 비용 발생 가능 |

---

## 스타일 관리

| 항목 | Tailwind CSS | Styled-Components |
|------|--------------|-------------------|
| 다크모드/반응형 | 미디어 쿼리 클래스 내장 | 직접 CSS 작성 필요 |
| 조건부 스타일링 | `classnames` 등의 도구 활용 | props 기반으로 쉽게 처리 가능 |
| 테마 적용 | Tailwind 설정파일(`tailwind.config.js`) 커스터마이징 | ThemeProvider 사용 |

---

## 사용 예시

### Tailwind CSS
```jsx
<button className="bg-blue-500 hover:bg-blue-700 text-white font-bold py-2 px-4 rounded">
  버튼
</button>
```

### Styled-Components
```jsx
import styled from 'styled-components';

const Button = styled.button`
  background: blue;
  &:hover {
    background: darkblue;
  }
  color: white;
  font-weight: bold;
  padding: 0.5rem 1rem;
  border-radius: 0.5rem;
`;

<Button>버튼</Button>
```


---

## 선택 기준

| 고려 요소 | Tailwind CSS 추천 | Styled-Components 추천 |
|-----------|-------------------|------------------------|
| 빠른 프로토타이핑 | O | X |
| 디자인 시스템 미리 정의 | O | X |
| 컴포넌트 기반 스타일링 | X | O |
| JavaScript에 CSS 통합 | X | O |
| 클래스 네이밍 피로감 없음 | X | O |

---

# 마치며

몇가지 컴포넌트가 반복적으로 많이 쓰이는 상황이라면 Styled Component 모듈화를 통해 반복적인 부분 해결

빠른 개발 속도가 필요하거나, 웹 사이트의 크기와 성능이 중요한 작업이라면 Tailwind CSS  
일관된 디자인 시스템 속에서 개발되어야 한다면 더더욱 추천

- **Tailwind CSS**: 빠른 개발과 일관된 디자인이 필요한 경우 적합. 단점은 클래스 난독화 및 JSX 내 혼잡도.
- **Styled-Components**: 유지보수성과 가독성이 중요한 팀 프로젝트에 적합. 다만 런타임 성능 이슈와 번들 크기 주의.

---

## 참고 링크

- [Tailwind CSS 공식 문서](https://tailwindcss.com/)
- [Styled-Components 공식 문서](https://styled-components.com/)
