# Tailwind CSS / Styled-Component 비교

프로젝트를 본격적으로 진행하기 전, 우리 팀은 또다른 고민에 직면했다. 챗봇같은 자연어 처리 관련한 기능에 대해서는 GPT API를 사용하기로 결정 했으니, 이젠 스타일링 라이브러리를 어떤 걸로 사용 해야 할지에 대해 말이다. 웹개발 프로젝트를 진행할 때 사람들이 가장 많이 사용하는 라이브러리는 크게 2가지라고 하더라. 기나긴(?) 전통을 자랑하는 **Styled-Components**와 떠오르는 신예… **Tailwind CSS**(+ 그리고 같이 많이 사용하는 **shadcn/ui**).. 

난 이전에 진행했던 프로젝트들에선, React Native를 사용했던 경우 말고는 다 Tailwind CSS를 사용했기 때문에.. 개인적으로는 Tailwind가 익숙하다. 그러나, 항상 라이브러리를 선택할 때는, 이것을 왜 골라서 사용 했는지에 대한 **“근거”**가 있어야 한다고 얼마 전에 깨달았기에.. 스타일링 라이브러리를 선택하기 위해서, 위 2가지의 라이브러리를 “**★심층분석★”** 해보려고 한다.

## Tailwind CSS와 shadcn/ui, 그리고 Styled-Components

### Tailwind CSS

Tailwind CSS는 초보자가 참으로 접근하기 쉬운 라이브러리인 것 같다. CSS 파일 따로 만들지 않고도.. html의 요소에 className으로 미리 정의된 유틸리티 클래스들을 집어 넣으면.. 빠르게 UI를 만들 수 있기 때문이다. 

아래는 `Button` 컴포넌트를 Tailwind CSS로 스타일링한 예시다. ~~(내게 너무 익숙한 형태…)~~

```tsx
// Button.tsx
export function Button() {
  return (
    <button className="bg-blue-500 hover:bg-blue-600 text-white font-semibold py-2 px-4 rounded">
      Click Me
    </button>
  );
}
```

Tailwind CSS의 주요 특징들은 아래와 같다.

- **Utility-First 접근 방식**
    
    Tailwind CSS는 미리 정의된 유틸리티 클래스(`className` 에다가 다 때려박는 방식)를 활용해서 빠르게 UI를 구성할 수 있도록 돕는 CSS 프레임워크다.
    
- **(재사용 가능한..) 컴포넌트 제공 X**
    
    Tailwind CSS는 재사용 가능한 UI 컴포넌트를 기본적으로 제공하지 않으며, 유틸리티 클래스들을 조합해서 개발자가 직접 UI를 구성해야 한다. 이는 구성 요소 중심 라이브러리(ex. shadcn/ui 등)와 Tailwind CSS 사이의 중요한 차이점 중 하나다.
    
- **높은 커스터마이징 가능성!**
    
    유틸리티 클래스들을 조합해서 UI를 직접 만들기 때문에 디자인 시스템에 맞게 자유롭게 커스터마이징이 가능하다. (애니메이션 등도 `transition`, `animation-delay` 등의 옵션을 활용해서 충분히 커스터마이징 가능하다!)
    

### Tailwind CSS + shadcn/ui

Tailwind CSS의 가장 큰 단점 중 하나는 “재사용할 수 있는” 컴포넌트를 제공하지 않는다는 것이다. 이러한 크나큰 Tailwind CSS의 단점을 해결해줄 수 있는 스타일링 라이브러리로 shadcn/ui가 있다. shadcn/ui를 아래와 같은 형태로 tailwind와 같이 사용할 수 있다.

아래는 `Button` 컴포넌트를 Tailwind CSS와 shadcn/ui로 스타일링한 예시다.

```tsx
// components/ui/button.tsx
import { cn } from "@/lib/utils";
import { ButtonHTMLAttributes } from "react";

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "default" | "outline";
}

export function Button({ className, variant = "default", ...props }: ButtonProps) {
  return (
    <button
      className={cn(
        "inline-flex items-center justify-center rounded-md text-sm font-medium transition-colors",
        variant === "default" && "bg-primary text-white hover:bg-primary/90",
        variant === "outline" && "border border-input bg-background hover:bg-accent hover:text-accent-foreground",
        className
      )}
      {...props}
    />
  );
}
```

Tailwind CSS와 같이 사용한 shadcn/ui의 주요 특징들은 아래와 같다.

- **컴포넌트 기반 접근 방식**
    
    shadcn/ui는 Tailwind CSS를 기반으로 한 컴포넌트 모음으로, 개발자가 직접 컴포넌트를 복사해서 프로젝트에 포함시킬 수 있다. (npm으로 설치해서 바로 사용하는 형태 X / 컴포넌트의 소스 코드 자체를 복사해서 프로젝트에 직접 포함시키는 방식)
    
- **높은 커스터마이징 가능성**
    
    `Toast`와 같은 기본적으로 제공하는 컴포넌트가 많고.. 구성 요소의 코드가 프로젝트에 직접적으로 포함되므로, 필요에 따라 자유롭게 수정하고 확장할 수 있다.
    
- **접근성 고려**
    
    사전 설계된 컴포넌트들이 웹페이지의 접근성을 고려해서 설계되어 있다. ~~(신기하네….)~~
    

결론적으로 정리하면, Tailwind를 더욱 생산적으로 활용할 수 있도록 도와주는 유연한 디자인 시스템 기반 도구라고 볼 수 있다. npm 설치도 필요가 없어서, `npm i` 일일이 할 것도 없고*(아 물론, tailwind는 npm으로 깔아놓고 시작해야 한다)*.. 디자인 일관성을 유지하기에도 용이하다고 볼 수 있다.

### Styled-Components

이 친구는 JavaScript의 템플릿 리터럴을 활용해서 CSS를 작성하고, 이를 React 컴포넌트에 직접 연결하는 방식의 스타일링 라이브러리…라고 한다. 난 이 친구를 React Native 프로젝트를 진행할 때 사용했던 기억이 있는데~~(그땐 사실 기능 구현 하느라 머리 아프던 시절이라 기억이 잘 안 난다)~~, 이 친구에 대해서도 간단히 한 번 짚고 넘어갈 필요가 있다.

아래는 `Button` 컴포넌트를 Styled-Components로 스타일링한 예시다.

```tsx
import styled from 'styled-components';

// primary prop의 값에 따라 버튼의 배경색과 텍스트 색상이 동적으로 변경되는 예시
const Button = styled.button<{ primary?: boolean }>`
  background: ${(props) => (props.primary ? 'blue' : 'white')};
  color: ${(props) => (props.primary ? 'white' : 'blue')};
  padding: 0.5rem 1rem;
  border: 2px solid blue;
  border-radius: 4px;
`;

export default Button;
```

Styled-Components의 주요 특징들은 아래와 같다.

- **스타일의 완전한 컴포넌트 캡슐화!**
    
    Styled-Components는 `Button`, `Card`, `Modal` 등 컴포넌트 단위의 스타일이 코드 수준에서 밀접하게 연결되어 있음. 이로 인해, 리팩토링과 유지보수에 용이하다고 볼 수 있다. (→ 전역 클래스 시스템인 tailwind와 다른 방식!)
    
- **동적 스타일링의 자유도와 표현력..!**
    
    아 물론.. tailwind에서도 동적 스타일링을 할 수는..? 있다. 근데, 아래와 같이 클래스를 조건부로 조합해야 하는게 조금… 가독성 측면에서 떨어질 수도 있다.
    
    ```tsx
    <button className={isPrimary ? "bg-blue-500" : "bg-white"} />
    ```
    
    Styled-Components를 사용하면, `props`를 사용해서 Tailwind CSS와 다르게.. 값 자체를 동적으로 처리할 수 있다.
    
- **CSS의 모든 기능을 활용 가능..!**
    
    Styled-Components는 진짜 CSS 문법을 그대로 사용할 수 있다! (미디어 쿼리, 중첩, 애니메이션 등)
    
    ```tsx
    const Card = styled.div`
      @media (min-width: 768px) {
        padding: 2rem;
      }
    `;
    ```
    
    이와 다르게, Tailwind에서는 미디어 쿼리도 클래스(`md:`, `lg:`) 형태로 제공되며, 복잡한 중첩 구조는 다루기 어렵고 제한적이다.
    
- **Next.js 등에서 SSR과 스타일 주입이 안정적~**
    
    Styled-Components는 SSR 시에도 자동으로 필요한 스타일만 style 태그로 삽입해 준다. Tailwind CSS도 SSR에서 사용하는 것 자체에는 문제가 없지만, 서버에서 렌더된 HTML에 불필요한 클래스들이 노출될 수 있고, 스타일의 “비주얼 일관성”은 개발자가 관리해야 한다고 한다! (DX(Developer eXperience) 관점에서는 Tailwind CSS가 열세라는 점….)
    

## 이젠.. 선택해야 할 때

이렇게 살펴본 스타일링 라이브러리들에 대해서 이젠.. 선택을 해야만 한다! 선택을 하기 위해서 위에서 살펴봤던 특징들을 바탕으로, 비교 기준 4가지 정도를 설정하고 테스트를 해볼까 하는데.. 나만의 비교 기준을 소개한다. ~~(반박 시 여러분 말씀이 다 맞습니다)~~

- 초기 개발 속도
    - “새 UI를 하나 구성할 때, 얼마나 빨리 만들어낼 수 있는가?”
- 스타일 재사용과 확장성
    - “한 번 만든 스타일을 얼마나 쉽게 재사용하고 확장할 수 있는가?”
- 최종 번들 크기 및 로딩 영향
    - “사용자 관점에서 퍼포먼스에 영향이 있는가?”
- 팀원 온보딩 및 협업 난이도
    - “새 팀원이 코드를 얼마나 빠르게 이해하고, 수정할 수 있는가?”

하나씩 테스트 해볼게… 잘 따라와라(?)

간단하게.. Next.js 15 환경에서 App Router와 Tailwind CSS v4를 사용해서, 공통적으로 **Button** 컴포넌트를 구현해서.. 아래의 요구사항들을 충족하는 버튼들을 3가지 방법으로 각각 구성해봤다.

[주요 요구 사항]

→ variant에 따른 스타일 분기 (ex. 기본 버튼 vs 테두리 버튼)

→ 사이즈 조절

→ hover, disabled 상태 처리

![스크린샷 2025-05-28 13.27.03.png](Tailwind%20CSS%20Styled-Component%20%E1%84%87%E1%85%B5%E1%84%80%E1%85%AD%201ff888e3b2198054872bcf78f36cefa8/%E1%84%89%E1%85%B3%E1%84%8F%E1%85%B3%E1%84%85%E1%85%B5%E1%86%AB%E1%84%89%E1%85%A3%E1%86%BA_2025-05-28_13.27.03.png)

### 비교기준1. 초기 개발 속도

개발을 시작할 때.. 초기에 개발 속도를 얼마나 빨리 가져갈 수 있느냐가 정말 중요하다. 특히, 지금과 같이 백엔드/프론트엔드/디자인 모두를 3주 안에 끝내야 하는 종합프로젝트의 경우에는 더욱 더…

- **Tailwind CSS (단독)**
    
    ```tsx
    <button className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
      기본 버튼
    </button>
    ```
    
    - UI 자체는 매우 빠르게 작성 가능
    - 조건부 class 조합은 점점 복잡해짐…
    - 디자이너 없는 팀이라던가.. 사이드 프로젝트하던가.. MVP 빨리 만들어야 되면 이만한 거 없음!
- **Styled-Components**
    
    ```tsx
    const Button = styled.button<{ variant: "default" | "outline" }>`
      ${({ variant }) =>
        variant === "outline"
          ? "border: 1px solid blue; color: blue;"
          : "background: blue; color: white;"}
    `;
    ```
    
    - 조건 분기와 커스터마이징이 선언적으로 깔끔함 (props로 넘긴 다음, 조건부 처리하면 되니까..)
    - CSS를 직접 작성해야 되서.. 초반 속도는 느리다
    - 조건이 많은 UI, 디자이너-개발자 협업 환경에서는 Styled-Components 사용하자
- **shadcn/ui 방식**
    
    ```tsx
    const buttonVariants = cva("px-4 py-2 rounded text-sm", {
      variants: {
        variant: {
          default: "bg-blue-600 text-white",
          outline: "border border-blue-600 text-blue-600",
        },
      },
    });
    
    <button className={buttonVariants({ variant: "outline" })}>버튼</button>
    ```
    
    - 3가지 방법 중에서 디자인 일관성, 접근성, 확장성이 모두 우수 (tailwind 기반에다가 컴포넌트 기반 접근 방식을 추가한 느낌이라..)
    - `cva`, `Slot`, `className` 조합 등.. 생소한 내용들에 대해 이해하고 적용하는 데 시간이 좀 걸림
    

### 비교기준2. 스타일 재사용과 확장성

스타일은 한 번만 만들고 끝나지 않겠지… (그래서 컴포넌트를 만드는 것일테니) 그래서, 스타일을 얼마나 쉽게 재사용하고, 변화에 따라 확장할 수 있는지가 라이브러리 선택의 중요한 기준이 된다.

- **Tailwind CSS (단독)**
    
    ```tsx
    <button className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
      기본 버튼
    </button>
    ```
    
    - `@apply` 또는 공통 컴포넌트로 재사용 가능
    - 클래스 조합이 많아질수록 관리 어려움
    - 빠르게 반복은 가능하지만, 확장 구조엔 불리함
- **Styled-Components**
    
    ```tsx
    const Button = styled.button<{ variant: "default" | "outline" }>`
      ${({ variant }) =>
        variant === "outline"
          ? "border: 1px solid blue; color: blue;"
          : "background: blue; color: white;"}
    `;
    ```
    
    - 컴포넌트 자체가 스타일 단위 → 재사용에 최적화
    - `props`, `ThemeProvier` 등으로 유연한 확장
    - 디자인 시스템과 커스터마이징에 강함
- **shadcn/ui**
    
    ```tsx
    const buttonVariants = cva("px-4 py-2 rounded", {
      variants: {
        variant: {
          default: "bg-blue-600 text-white",
          outline: "border border-blue-600 text-blue-600",
        },
      },
    });
    ```
    
    - `cva()`로 변형 가능한 재사용 구조
    - 복사해서 프로젝트 내부에 두고 자유롭게 커스터마이징
    - 확장성, 일관성, 접근성까지 갖춘 구조

### 비교기준3. 최종 번들 크기 및 로딩 영향

웹 애플리케이션의 성능은… UX에 직접적인 영향을 미친다. 특히, 초기 로딩 속도와 렌더링 성능은 사용자 이탈률과 SEO에 큰 영향을 미치니깐.. 스타일링 라이브러리 선택 시 이러한 사안들을 고려하는 게 중요하다…! 앞서 살펴봤던 3가지 라이브러리에 대해서, 이러한 측면에 대해 어떤 차이를 보이는지 한 번 살펴볼 거다.

- **Tailwind CSS (단독)**
    
    이 친구는 Utility-First 프레임워크라, 사용하지 않는 CSS를 제거하는 PurgeCSS 기능을 통해 번들 크기를 최소화한다. 실제로, 넷플릭스는 Tailwind를 사용해서 전체 웹사이트의 CSS 크기를 6.5kB로 유지하고 있다고… 한다!
    
    - 장점: 사용하지 않는 CSS 제거로 번들 크기 최소화 / 빠른 빌드 시간과 높은 성능
    - 단점: 클래스 네이밍 복잡해지면 답 없음 / 커스터마이징 시 추가 설정 필요할수도..?
- **Styled-Components**
    
    이 친구는 CSS-in-JS 방식으로, 스타일을 JavaScript 코드 내에서 정의한다고 함. 근데, 이 방식은 런타임에 스타일을 계산하니까.. 번들 크기가 증가하고 성능 저하가 발생할 수 있다!
    
    - 장점: 컴포넌트 기반 스타일링으로 재사용성 높음 / 동적 스타일링이 용이
    - 단점: 런타임 스타일 계산으로 인한 성능 저하 / 번들 크기 증가
- **shadcn/ui**
    
    이 친구는 Tailwind CSS와 Radix UI를 기반으로 한 컴포넌트 라이브러리로, 컴포넌트를 프로젝트에 복사해서 사용하는 방식이다. 이는 불필요한 코드가 포함되지 않아서 번들 크기를 최소화시킬 수 있고, 필요한 부분만 선택적으로 사용 가능하다고 한다!
    
    - 장점: 필요한 컴포넌트만 선택적으로 사용 가능 / Tailwind CSS의 이점을 그대로 활용 / 높은 커스터마이징 가능성
    - 단점: 초기 설정과 구성에 시간이 소요될 수 있음 / 공식적인 컴포넌트 수가 제한적일 수 있음

### 비교기준4. 팀원 온보딩 및 협업 난이도

팀 규모가 커질수록.. 그리고 새로운 개발자가 프로젝트에 참여할수록 스타일링 시스템의 러닝 커브와 협업 효율성은 생산성에 매우 큰 영향을 끼칠 수 있다! 이러한 부분에 대해서도 한 번 비교를 해볼 필요가 있다.

- **Tailwind CSS (단독)**
    
    className에다가 바로 때려박는 매우 단순하지만(개발 속도는 매우 빠름!).. 어떻게 보면 막무가내로 보일 수 있는 방법이다! 새로운 팀원이 이 방식을 처음 접할 경우에는 러닝 커브가 좀 빡셀 수도 있다. 특히, className이 복잡해지면 코드 가독성이 떨어지는 건 덤.
    
    - 장점: 빠른 스타일링 및 프로토타이핑 가능 / 클래스 기반으로 일관된 스타일 적용
    - 단점: 복잡한 클래스 조합으로 인한 가독성 저하 / 새로운 팀원의 러닝 커브 존재
- **Styled-Components**
    
    이 친구는 CSS-in-JS 방식으로… 음? CSS-in-JS라는 방식이 좀 생소하지? 컴포넌트 기반 개발에 익숙한 개발자한텐 직관적일 수 있는데, CSS와 JavaScript를 동시에 이해해야 해서 초기 러닝 커브가 있을 수 있다.
    
    - 장점: 컴포넌트 기반 스타일링으로 재사용성 높음 / 동적 스타일링이 용이
    - 단점: CSS-in-JS에 대한 이해 필요 / 초기 설정 및 러닝 커브 존재
- **shadcn/ui**
    
    이 친구는 Tailwind CSS와 Radix UI를 기반으로 한 컴포넌트 라이브러리라고 앞서 말했다. 컴포넌트를 프로젝트에 복사해서 사용하는 방식..인데…! 이는 불필요한 코드가 포함되지 않아서 번들 크기 최소화 가능하고… 디자인 시스템을 기반으로 해서 팀 간 협업을 유리하게 만들 수 있다!
    
    - 장점: 필요한 컴포넌트만 선택적으로 사용 가능 / 디자인 시스템 기반으로 일관된 스타일 유지 / 팀 간 협업에 유리한 구조
    - 단점: 초기 설정과 구성에 시간이 소요될 수 있음 / 공식적인 컴포넌트 수가 제한적일 수 있음

## 마무리

프로젝트의 성격과 팀의 구성에 따라 적절한 스타일링 라이브러리를 선택하는 것은 매우 중요하다(개발자들의 러닝 커브 / 라이브러리의 경량화 등..) 아래는 앞서 살펴본 각 라이브러리의 특성과 추천 상황을 요약한 표다.

| 비교 기준 | Tailwind CSS | Styled-Components | shadcn/ui |
| --- | --- | --- | --- |
| 초기 개발 속도 | 매우 빠름 | 중간 | 빠름 |
| 스타일 재사용과 확장성 | 제한적 | 높음 | 매우 높음 |
| 번들 크기 및 성능 | 작고 빠름 | 크고 느림 | 작고 빠름 |
| 온보딩 및 협업 난이도 | 낮음 | 중간 | 낮음 |
| 추천 상황 | 빠른 프로토타이핑, 소규모 프로젝트 | 컴포넌트 기반 개발, 중간 규모 프로젝트 | 디자인 시스템 기반, 대규모 프로젝트 |

주요 기업들이 사용하는 시스템 선택 사례는 아래와 같다.

- **Netflix**: Tailwind CSS를 활용하여 Netflix Top 10 페이지를 구성 / 전체 CSS 크기를 6.5kB로 유지하여 최적화된 성능 달성
- **shadcn/ui**: Vercel, OpenAI, Replit 등 다양한 기업에서 shadcn/ui를 사용하여 일관된 디자인 시스템과 높은 커스터마이징 가능성을 활용 중!
- **Naver:** Tailwind CSS, shadcn/ui을 사용해서 커스터마이징이 쉽고 가벼운 UI 컴포넌트를 활용 중

우리의 상황은 3주 안에 빠르게 프로젝트를 진행해야 하고, SSR 환경에서 문제 없이 동작하는 라이브러리를 선택하는 것이 중요하다. 협업 난이도가 그리 높지 않으면서, 기반이 될 수 있는 디자인 시스템을 완벽하게 확립을 할 수 없는 상황에서, 우리는 Tailwind CSS (필요 시엔 shadcn/ui의 기본 컴포넌트를 활용)를 사용하는 것이 맞다는 판단이다.