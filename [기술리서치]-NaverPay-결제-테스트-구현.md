# 시작하며
1. '네이버페이 센터' 가입 필수
2. 사업자 등록 필요
3. 네이버페이센터 가입 심사 완료 후 페이센터 ID 가 생성되면 등록된 메일로 Client ID, Client Secret 키 전송

### 참고
[네이버 페이 개발자센터 바로가기_개발자 체험용](https://developers.pay.naver.com/docs/v2/api) <br>
[네이버 페이 개발 가이드](https://guide-fin.ncloud-docs.com/docs/chatbot-chatbot-6-4)

### 네이버 페이 개발자 센터 '체험하기' 기능을 통해 가입 심사 없이 테스트 개발 진행

## ✅ 개발 프로세스
### 1. [네이버 페이 개발자센터 바로가기_개발자 체험용](https://developers.pay.naver.com/docs/v2/api) 에서 '체험하기' 버튼을 클릭한다
![image](https://github.com/user-attachments/assets/f833d854-7cc6-42c9-a765-48e42396d436)


### 2. 결제 연동 체험하기 코드를 참고하여 NextJS 코드로 변환한다
![image](https://github.com/user-attachments/assets/bbddc1f4-a29d-440a-a19c-2f03fee152aa)
우선 코드는 JavaScript로 구현되어 있는데 typeScript 기반으로 변경하면 다음과 같다.

```lua
next-api-integration-lab/
├── .env.local                       🔐 네이버페이 Client ID, chain ID 등 보관
├── next.config.js
├── package.json
├── tsconfig.json

├── src/
│   ├── app/
│   │   └── naverpay/
│   │       └── page.tsx           ✅ 결제 버튼 및 결제창 호출 페이지
│   │
│   └── types/
│       └── naverpay.d.ts          ✅ window.Naver 타입 선언 파일 (전역 확장)

```

## 네이버페이 SDK 글로벌 객체 타입 선언
### types/naverpay.d.ts
TypeScript에서 네이버페이 결제 SDK의 전역 객체(window.Naver.Pay)를 안전하게 사용하기 위해 타입을 선언하는 역할

```ts
export {};

declare global {
  interface Window {
    Naver: {
      Pay: {
        create: (config: {
          mode: "development" | "production";
          clientId: string;
          chainId: string;
        }) => {
          open: (params: {
            merchantPayKey: string;
            productName: string;
            productCount: string;
            totalPayAmount: string;
            taxScopeAmount: string;
            taxExScopeAmount: string;
            returnUrl: string;
          }) => void;
        };
      };
    };
  }
}
```

```ts
declare global
```
- NaverPay SDK 를 사용할 수 있는 window으로 타입 확장하기 위해 Window로 인터페이스 이름을 정의
- 타입을 확장한 Window 타입을 전역 타입으로 선언하기 위해 declare global 사용

```ts
export {}
```
- declare global은 모듈 내부에서만 유효함으로, 해당 파일이 **모듈**이 아니면 declare global 자체가 무시되거나 오류가 발생할 수 있음. 
- 아무것도 export 하지 않더라도 export {}를 쓰면 해당 파일은 모듈 스코프로 취급하여 declare global을 정상 작동하게 만들고, 전역 스코프 오염을 방지
- declare global이 정상 작동한다면 확장된 Window 타입을 안전하게 전역적으로 사용 가능

### naverpay/page.tsx
```ts
"use client";

import Script from "next/script";
import { useEffect, useRef } from "react";

export default function NaverPayPage() {
  const buttonRef = useRef<HTMLButtonElement | null>(null);

  const clientId = process.env.NEXT_PUBLIC_NAVER_CLIENT_ID!;
  const chainId = process.env.NEXT_PUBLIC_NAVER_CHAIN_ID!;
  const merchantPayKey = process.env.NEXT_PUBLIC_NAVER_MERCHANT_PAY_KEY!;
  const returnUrl = process.env.NEXT_PUBLIC_NAVER_RETURN_URL!;

  useEffect(() => {
    if (!window.Naver?.Pay) return;

    const oPay = window.Naver.Pay.create({
      mode: "development",
      clientId,
      chainId,
    });

    const button = buttonRef.current;
    if (button) {
      const handleClick = () => {
        oPay.open({
          merchantPayKey,
          productName: "상품명",
          productCount: "1",
          totalPayAmount: "1000",
          taxScopeAmount: "1000",
          taxExScopeAmount: "0",
          returnUrl,
        });
      };
      button.addEventListener("click", handleClick);
      return () => {
        button.removeEventListener("click", handleClick);
      };
    }
  }, [clientId, chainId, merchantPayKey, returnUrl]);

  return (
    <>
      <Script src="https://nsp.pay.naver.com/sdk/js/naverpay.min.js" strategy="afterInteractive" />
      <div>
        <h1>네이버페이 테스트</h1>
        <button ref={buttonRef}>네이버페이 결제 버튼</button>
      </div>
    </>
  );
}
```

# 마치며
GPT 의 도움을 받기는 했지만 타입명을 왜 그렇게 정의한 것인지, 각 코드의 역할은 무엇인지 코드리뷰를 통해 스스로 생각하고 공부할 수 있게 되었다. 