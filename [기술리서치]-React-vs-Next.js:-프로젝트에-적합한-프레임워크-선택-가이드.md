# 시작하며

우리 팀은 React를 사용할지 Next.js를 사용할지 각각의 특징과 장단점 및 우리 프로젝트에는 어떤 것을 사용하는 것이 좋을지 기술 리서치를 통해 알아보고 사용할 스택을 결정하기로 했다.  
Next.js를 사용한다고 하더라도, 사용에 대한 확실한 근거나 이유가 있어야 한다고 판단하여 두 프레임워크를 비교하고자 한다.

# React vs Next.js


## React

React는 Facebook에서 개발한 UI 라이브러리로, 컴포넌트 기반의 SPA(Single Page Application)를 만들 수 있도록 도와준다.

**장점**  
- 필요한 만큼만 구성 가능: 라우팅, 상태관리, 빌드도구 등을 개발자가 자유롭게 선택 가능
- 가볍고 유연함: 작은 프로젝트에 적합하고 학습 곡선이 낮음
- 생태계가 매우 크고 커뮤니티 활발함

**단점** 
- 라우팅, SSR, 코드 분할 등은 직접 설정해야 함
- SEO가 필요한 서비스에 불리함 (기본적으로 CSR이기 때문)
- 초기 로딩 속도가 느릴 수 있음

## Next.js

Next.js는 React 기반의 프레임워크로, 파일 기반 라우팅, SSR/SSG 지원, 서버 컴포넌트 등 다양한 기능이 포함되어 있어 React를 확장한 구조로 볼 수 있다.

**장점**
- App Router 지원: 서버 컴포넌트 기반 구조 → 초기 로딩 속도 향상 가능
- 파일 기반 라우팅: 폴더 구조만으로 라우팅 설정 가능
- SSR/SSG/Caching 유연하게 지원: 데이터 렌더링 방식 선택 가능
- API Route 내장: 간단한 백엔드 기능도 함께 구현 가능

**단점**
- 학습 곡선이 더 높음: 서버/클라이언트 컴포넌트 개념 필요
- 불필요하게 SSR을 남용하면 오히려 성능 저하
- 기능이 많아 작은 프로젝트에서는 과할 수 있음

# 비교

## 라우팅 방식 비교

### React

```ts
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Home from './pages/Home';
import About from './pages/About';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### Next.js

```ts
// /app/about/page.tsx → `/about`

export default function AboutPage() {
  return <h1>About Page</h1>;
}
```

## 데이터 Fetching 방식 비교

### React (Client Side Rendering, CSR)

```ts
import { useEffect, useState } from 'react';
import axios from 'axios';

function Products() {
  const [data, setData] = useState([]);

  useEffect(() => {
    axios.get('/api/products')  // 클라이언트가 직접 요청
      .then(res => setData(res.data))
      .catch(err => console.error(err));
  }, []);

  return <ul>{data.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

### Next.js App Router (Server Component에서 Fetch)

```ts
import axios from 'axios';

async function getProducts() {
  const res = await axios.get('https://api.example.com/products'); // 서버에서 요청
  return res.data;
}

export default async function ProductPage() {
  const products = await getProducts();

  return <ul>{products.map(p => <li key={p.id}>{p.name}</li>)}</ul>;
}
```

### Next.js App Router (Client Component + useEffect + axios 조합으로 Fetch)

```ts
// 1. app/products/page.tsx – Server Component (기본)

import ProductList from './ProductList';

export default function ProductsPage() {
  return (
    <div>
      <h1>상품 목록</h1>
      <ProductList />
    </div>
  );
}
```

```ts
// 2. app/products/ProductList.tsx – Client Component (useEffect + axios 사용)

'use client';

import { useEffect, useState } from 'react';
import axios from 'axios';

type Product = {
  id: number;
  name: string;
};

export default function ProductList() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');

  useEffect(() => {
    axios.get('/api/products')
      .then(res => {
        setProducts(res.data);
        setLoading(false);
      })
      .catch(err => {
        setError('데이터를 불러오는 데 실패했습니다.');
        setLoading(false);
      });
  }, []);

  if (loading) return <p>로딩 중...</p>;
  if (error) return <p>{error}</p>;

  return (
    <ul>
      {products.map(product => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

| **항목** | **React** | **Next.js** |
| --- | --- | --- |
| **라우팅** | 직접 구현 필요 (React Router 등) | 파일 기반 라우팅 제공 |
| **SSR 지원** | 직접 구현 필요 | 기본 제공 (SSR, SSG, ISR) |
| **초기 로딩 성능** | CSR 방식으로 상대적으로 느릴 수 있음 |SSR/SSG로 빠름 |
| **SEO 최적화** | 별도 설정 필요 | 자연스럽게 처리됨 |
| **설정/구조** | 자유도 높지만 직접 구성해야 함 | 대부분 내장됨 (빠른 개발 가능) |
| **러닝커브** | 낮음 | 다소 높음 (서버 렌더링 개념 포함) |
| **사용자 상호작용 중심의 SPA** | 적합 | 불필요한 SSR은 오히려 오버헤드 |



# 마치며

우리 팀은 앞으로 진행할 프로젝트의 기술 스택을 결정하기 위해 React와 Next.js를 비교했다.  
아직 프로젝트의 기능이 모두 확정된 것은 아니지만, 일정 수준의 **구조화**, **페이지 기반 라우팅**, **서버 데이터 통신**, 그리고 **성능 최적화 고려**가 필요한 웹 프로젝트가 될 가능성이 있다.

React는 개발 자유도가 높고 가볍지만, 대부분의 기능을 수동으로 구성해야 하기 때문에 프로젝트가 커질수록 복잡성이 증가할 수 있다.

반면 Next.js는 기본적으로 SSR/SSG, 라우팅, 서버/클라이언트 분리가 내장되어 있어 빠른 프로토타이핑과 유지보수에 유리하며, 기능 확장성과 구조화에 더 적합하다고 판단된다.

**따라서 우리 팀은 현시점에서 Next.js를 기본 스택으로 고려**하고, 프로젝트 세부 사항에 따라 SSR/CSR 전략은 유동적으로 적용하는 방향이 적절하다고 생각한다.

특히 사용자의 상호작용이 많은 화면에는 Client Component를, 데이터 중심 페이지에는 Server Component와 SSG/SSR을 유동적으로 조합함으로써 성능과 유지보수의 균형을 맞출 수 있을 것이라 판단된다.

