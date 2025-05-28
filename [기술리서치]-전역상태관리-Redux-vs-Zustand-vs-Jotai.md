# 시작하며
우리 팀은 전역 상태 관리로 Redux와 Zustand Jotai 중 기술리서치를 통해 각각의 장단점을 살펴보고, 종합프로젝트 요구사항과 다른 라이브러리와의 호환성을 고려해 어떤 프레임워크를 쓰면 좋을지에 자료 조사이다.

# Redux vs Zustand vs Jotai
![image](https://github.com/user-attachments/assets/91febd9f-3047-4bf7-9892-40afc78671f4)

# 전역 상태 관리 라이브러리 비교: Redux vs Zustand vs Jotai

## 📌 요약 정리 

| 항목 | **Redux** | **Zustand** | **Jotai** |
|------|-----------|-------------|-----------|
| **핵심 철학** | Flux 패턴 기반 중앙 집중식 관리 | 훅 기반 단순한 store 함수 | Atom 기반 최소 단위 상태 관리 |
| **API 방식** | 액션 → 리듀서 → 스토어 | `create` 훅으로 상태 정의 | `atom`으로 상태 정의, `useAtom`으로 사용 |
| **러닝 커브** | 높음 (**보일러플레이트** 존재) | 매우 낮음 (직관적) | 낮음 (useState 유사) |
| **파일 구성** | 복잡 (slice, reducer, action 등 분리) | 단일 파일로 충분 | atom 파일 + 컴포넌트에서 호출 |
| **성능 최적화** | 수동 최적화 필요 (`memo`, `selector`) | 자동으로 필요한 컴포넌트만 리렌더 | atom 의존성 추적으로 리렌더 최소화 |
| **디버깅 도구** | Redux DevTools (강력) | 미들웨어로 로깅 가능 | 개발자 도구 제공 (기본 수준) |
| **비동기 처리** | Redux-Thunk, Redux-Saga 등 | 자체 지원 + 미들웨어 구성 | async atom, derived atom |
| **SSR 호환성** | `next-redux-wrapper` 필요 | SSR 패턴 공식 지원 | Provider 감싸면 작동 |
| **TypeScript 호환성** | Redux Toolkit 기준 우수 | 타입 추론 우수 | 타입 지원 우수 |
| **프로젝트 규모** | **대규모**에 적합 | **중소 규모** 적합 | **중소 규모**, 세밀한 상태 제어 |
| **커뮤니티** | 매우 큼 | 작지만 빠르게 성장 | 비교적 작음 |
| **사용 기업** | 카카오, 네이버, 쿠팡 등 | 피그마, 리디, 당근 등 | 마켓컬리, 채널톡 등 |
| **번들 크기** | 큼 (~20kb 이상) | 작음 (~1kb) | 매우 작음 (~2kb) |
| **Provider 필요** | O | X | O |

**보일러 플레이트**: 기계적으로 반복해서 작성하지만, 기본적으로 꼭 필요한 코드

---

## ✅ 선택 가이드

| 상황 | 추천 |
|------|------|
| 복잡한 상태 로직, 디버깅이 중요한 프로젝트 | **Redux** |
| 직관적인 API, 빠른 개발, SSR 필요 | **Zustand** |
| 최소 단위 상태 추적, 성능 최적화 | **Jotai** |

---

## 💡 부가 참고

- **Redux**는 상태 흐름을 추적해야 하는 규모가 있는 팀/기업 프로젝트에 적합.
- **Zustand**는 React Hook 기반으로 빠르게 구현 가능하며 퍼포먼스도 우수.
- **Jotai**는 atom으로 상태를 잘게 나누어 불필요한 리렌더링 없이 처리 가능.


# 상세 설명

## Redux
#### 장점
- **예측 가능성**: 상태 변화가 액션과 리듀서를 통해 명확하게 추적 가능.
- **중앙 집중식 관리**: 모든 전역 상태를 한 곳에서 관리, 대규모 프로젝트에 적합.
- **디버깅/테스트 용이**: Redux DevTools 등 강력한 개발자 도구 지원.
- **확장성**: 미들웨어(Redux-Saga, Redux-Thunk)로 비동기 처리, 로깅 등 다양한 확장 가능.
- **TypeScript 호환**: Redux Toolkit 기반으로 타입 안전성 보장.

#### 단점
- **복잡한 설정**: 스토어, 액션, 리듀서 등 초기 셋업이 복잡하고 러닝커브가 높음.
- **보일러플레이트**: 코드량이 많아짐, 작은 프로젝트에는 과도할 수 있음.
- **Next.js SSR 대응**: 서버/클라이언트 분리 필요, store 인스턴스 per-request 생성 필요.

#### Next.js/TypeScript 호환
- 공식적으로 Next.js와의 통합 가이드 존재, SSR 환경에서 store 분리 필요.
- Redux Toolkit + next-redux-wrapper 조합이 표준.

```ts
// store.ts
import { configureStore } from '@reduxjs/toolkit';
export const makeStore = () => configureStore({ reducer: { /* your reducers */ } });
export type AppStore = ReturnType<typeof makeStore>;
export type RootState = ReturnType<AppStore['getState']>;
export type AppDispatch = AppStore['dispatch'];
```

```ts
// _app.tsx
import { Provider } from 'react-redux';
import { makeStore } from './store';

function MyApp({ Component, pageProps }) {
  const store = makeStore();
  return (
    <Provider store={store}>
      <Component {...pageProps} />
    </Provider>
  );
}
```

### 사용 기업
![image](https://github.com/user-attachments/assets/ce078f14-e941-4afb-9354-ae23e3271ba1)

카카오, 네이버, 라인, 쿠팡, 우아한 형제들, 와디즈, 중고나라, 11번가, 카카오페이, 두나무, 당근, 네이버웹툰, 카카오엔터Tech, 마켓컬리, 우아한 형제들Tech, 스노우, 버드뷰(화해), 여기어때, 야놀자, 무신사, 브랜디, 스타일쉐어, 카카오모빌리티, 쏘카,  SK플래닛


## Zustand
#### 장점
- **간단한 API**: 훅 기반, 별도 Provider 불필요. 상태 정의와 사용이 매우 직관적.
- **경량/빠른 성능**: 번들 크기가 작고, 필요한 컴포넌트만 리렌더링.
- **SSR 지원**: Next.js에서 SSR/CSR 모두 자연스럽게 동작, store 인스턴스 분리 전략 제공.
- **TypeScript 호환**: 타입 추론과 타입 안전성이 우수.
- **미들웨어 지원**: 로깅, 퍼시스턴스 등 확장 가능.

#### 단점
- **복잡한 상태 관리 한계**: 매우 복잡한 상태 트리, 대규모 엔터프라이즈에는 Redux만큼 강력하지 않을 수 있음.
- **커뮤니티 규모**: Redux에 비해 자료와 커뮤니티가 작음.

#### Next.js/TypeScript 호환
- SSR/CSR 모두 지원, store 분리 패턴 공식 제공.
- TypeScript와의 통합이 쉽고, 타입 추론이 자연스러움

```ts
// store.ts
import { create } from 'zustand';

type State = { count: number; increase: () => void; };
export const useStore = create<State>((set) => ({
  count: 0,
  increase: () => set((state) => ({ count: state.count + 1 })),
}));
```

```ts
// 컴포넌트에서 사용
import { useStore } from './store';
function Counter() {
  const { count, increase } = useStore();
  return <button onClick={increase}>{count}</button>;
}
```

### 사용 기업
![image](https://github.com/user-attachments/assets/6f181dd8-b538-4b0b-a976-aacfdfce01ba)
![image](https://github.com/user-attachments/assets/2802c36e-9efa-41d0-ae3c-32f220e8d16e)


## Jotai

#### 장점
- **초경량/Atomic 모델**: 2kb 내외의 작은 크기, 상태를 atom 단위로 분리하여 미세하게 관리.
- **불필요한 리렌더링 최소화**: atom 단위로 의존성 추적, 필요한 컴포넌트만 리렌더링.
- **간결한 코드/유연성**: useState와 유사한 API, 작은 프로젝트부터 대규모까지 확장 가능.
- **TypeScript/Next.js 호환**: 타입 지원 강력, SSR/CSR 모두 지원.
- **다양한 유틸리티**: 비동기 atom, 파생 atom 등 고급 기능 지원.

#### 단점
- **복잡한 상태 트리 설계시 고려 필요**: atom이 많아지면 관리가 어려울 수 있음.
- **커뮤니티/레퍼런스**: Redux보다는 작지만 꾸준히 성장 중.

#### Next.js/TypeScript 호환
- 공식적으로 Next.js, React Native 등과 호환.
- Provider로 루트 감싸기만 하면 SSR/CSR 모두 자연스럽게 동작

```ts
// store.ts
import { atom } from 'jotai';
export const countAtom = atom(0);
```

```ts
// _app.tsx
import { Provider } from 'jotai';
function MyApp({ Component, pageProps }) {
  return (
    <Provider>
      <Component {...pageProps} />
    </Provider>
  );
}
```

```ts
// 컴포넌트에서 사용
import { useAtom } from 'jotai';
import { countAtom } from './store';
function Counter() {
  const [count, setCount] = useAtom(countAtom);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

### 사용 기업
![image](https://github.com/user-attachments/assets/596305a6-7ce7-4a6c-ac4c-13ccdd70d8b1)
![image](https://github.com/user-attachments/assets/480f4fd4-8bbf-4a88-ba56-0819f32e9673)

## 비교 정리
![image](https://github.com/user-attachments/assets/2286a847-e334-45b0-994e-5ebe7ad231aa)


## 결론 및 선택 가이드
- 대규모, 복잡한 비즈니스 로직, 상태 추적/디버깅이 중요:
→ **Redux** (Redux Toolkit 추천)

- 간단~중간 규모, 빠른 개발, SSR/CSR 자연스러운 전역 상태:
→ **Zustand**(Next.js 공식 예제 및 다양한 미들웨어 활용)

- 원자적 상태 분리, 불필요한 리렌더 최소화, useState 대체:
→ **Jotai** (작고 빠른 상태 관리, atom 단위 확장)
