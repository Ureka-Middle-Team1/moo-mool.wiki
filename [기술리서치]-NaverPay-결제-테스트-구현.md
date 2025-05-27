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

## 1. API Routes로 간단한 BE 구현
Nexjs에서는 app/api/hello.ts와 같이 api폴더 내 .ts파일을 생성하면 자동으로 해당 경로가 API 엔드포인트로 인식된다. 즉 사진 상 api폴더 내에 있는 chat, docs,echo, message는 각각 하나의 API 엔드포인트이며 locahost:5317/echo 이런식으로 url에 request요청을 하면 응답을 받을 수 있다.

![image](https://github.com/user-attachments/assets/4ffcec16-df52-41df-9a42-181160d1deb1)

이를 활용해 가장 먼저 간단한 GET가 POST요청을 처리할 수 있는 /api/echo API를 만들었다
```typescript
// api/echo/route.ts
import { NextRequest, NextResponse } from "next/server";

export async function GET(request: NextRequest) {
  const { searchParams } = new URL(request.url);
  const message = searchParams.get("message") || "Hello from GET!";
  return NextResponse.json({ received: message });
}
export async function POST(request: NextRequest) {
  const body = await request.json();
  const message = body.message || "Hello from POST!";
  return NextResponse.json({ received: message });
}
``
이 API는 단순히 클라이언트가 보낸 메시지를 그대로 돌려주는 역할을 한다
![image](https://github.com/user-attachments/assets/d3e21437-b495-4e91-bbb0-ee916a2c13d7)

## 2. DB연동 : Prisma + MySQL
단순 API에서 더 나아가, 실제 DB와 연결되는 BE를 구성해보기 위해 ORM으로 Prisma를 도입했다. MySQL과 연동해 유저 정보를 저장하고 불러오는 기능을 구현했다

.env파일에 MySQL연결 정보 (DB URL)를 작성한 후, prisma/shcema.prisma파일에 데이터 모델을 정의하고 마이그레이션을 진행했다.
![image](https://github.com/user-attachments/assets/7a78a1ca-a47d-4c96-a676-d4da04744069)
```typescript
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mysql"
  url      = env("DATABASE_URL")
}

model EchoMessage {
  id        Int      @id @default(autoincrement())
  message   String
  createdAt DateTime @default(now())
}
```
이후 /api/message와 같은 경로로 메세지 데이터를 생성, 조회할 수 있는 API를 만들어 실제 BE서비스처럼 다루었다

```typescript
import { NextRequest, NextResponse } from "next/server";
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export async function POST(request: NextRequest) {
  const { message } = await request.json();
  const saved = await prisma.echoMessage.create({
    data: { message },
  });

  return NextResponse.json({
    id: saved.id,
    message: saved.message,
    createdAt: saved.createdAt,
  });
}

export async function GET() {
  const messages = await prisma.echoMessage.findMany({
    orderBy: { createdAt: "desc" },
    take: 10,
  });

  return NextResponse.json({ messages });
}
```
![image](https://github.com/user-attachments/assets/92479b8f-73c8-4b58-a45d-d404598769d7)

## 3. FE API연결

Nextjs API Route로 작성한 BE API가 실제로 잘 동작하는지 확인하기 위해, 간단한 테스트 페이지를 만들어 클라이언트 환경에서 직접호출해 보았다
```typescript
//app/db-api-test/page.tsx
"use client";

import { useState } from "react";
import type { EchoMessage } from "@prisma/client";

export default function DbApiTestPage() {
  const [message, setMessage] = useState("");
  const [messagePostResponse, setMessagePostResponse] = useState("");
  const [messageList, setMessageList] = useState<EchoMessage[]>([]);

  const handleMessagePost = async () => {
    try {
      const res = await fetch("/api/message", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify({ message }),
      });
      const data: EchoMessage = await res.json();
      setMessagePostResponse(`ID: ${data.id}, 메시지: ${data.message}`);
    } catch (error) {
      setMessagePostResponse("메시지 POST 실패");
      console.error(error);
    }
  };

  const handleMessageGet = async () => {
    try {
      const res = await fetch("/api/message");
      const data: { messages: EchoMessage[] } = await res.json();
      setMessageList(data.messages);
    } catch (error) {
      console.error(error);
    }
  };

  return (
    <div style={{ padding: "2rem" }}>
      <h1>📦 DB API 테스트 (Prisma)</h1>
      ...
    </div>
  );
}
```
여기서 일반적으로 FE에서 api를 호출하는 방식으로 fetch를 사용해 간단히 api를 연동해보았다. 이를 통해 client요청, api호출, db연결해 조회+생성 기능까지 잘 작동하는 것을 확인할 수 있었다.

# 마치며
이번 테스트를 통해 Next.js의 API Route 기능과 Prisma ORM을 활용하여 백엔드 시스템을 구현하는 전반적인 흐름을 파악했다. 기존에 JPA나 MyBatis만 사용해봤던 입장에서, Prisma는 상대적으로 새로운 도구였기 때문에 데이터 모델 정의, 마이그레이션, 타입 기반 쿼리 작성 방식 등에서 익숙해지는 과정이 필요할 것 같다.

하지만 동시에 느낀 점은, Java Spring에 비해 구현이 훨씬 단순하고 진입 장벽이 낮다는 점, 그리고 Next.js의 프론트엔드 환경 안에서 백엔드 API와 데이터베이스까지 함께 다룰 수 있기 때문에 배포 구조가 단순하고 유지 보수도 용이하다는 점이다.

Next.js 기반의 서버리스 백엔드 환경은 작은 규모의 프로젝트나 빠른 프로토타입 개발, 혹은 프론트엔드 중심의 팀이 빠르게 풀스택 기능을 구현할 때 상당한 장점을 가지는 것 같다.