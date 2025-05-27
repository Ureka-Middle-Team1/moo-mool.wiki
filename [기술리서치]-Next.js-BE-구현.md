# 시작하며
프로젝트 중 Nextjs로 BE를 구축해보자는 제안이 있어, Server less환경에서 Nextjs만으로 BE API를 어느정도 수준까지 구현 가능한 지 프로젝트 시작 전 테스트해보았다.

우선 기존에는 Java Spring 기반으로 BE API 시스템을 구축하고 Next는 FE파트만을 담당해 통신할 예정이었다. 그러나 외부 API연동을 Next를 기반으로 하다보니다 Nextjs에서 API Route 기능을 활용해 nodejs기반의 BE를 구축할 수 있음을 알게되었고, 조사를 통해 Prisma라는 ORM을 활용해 Mysql DB연동까지 가능하다는 것까지 알아냈다.

그렇다면 사실 FE 파트로써 풀스택 서비스를 만드는데 낯선 Java spring 프레임 워크를 고집할 이유가 없었고, 같은 프로젝트 내에서 FE BE모두 구현 가능하도록 Nextjs환경에서 풀스택으로 진행하기로 결정했다.

이는 팀원 모두가 FE에 특화되어 있어 Java보다는 Typescript언어에 익숙하기도 하고 BE의 고도화 보다는 FE에 시간과 에너지를 집중하자는 원칙하에 BE 개발비용이 적은 방향을 선택한 것이었다.

하지만, Next기반의 BE구축은 팀원 모두 처음이었기에 어느정도 수준까지 API를 구축할 수 있는지 테스트해보고자 테스트용 레포 (next-api-integration-lab)을 파고 next 프로젝트를 생성해 BE 구축을 포함한 다양한 API연동( Open AI API, Kakao login, 결제 API)을 테스트했다.

# Next.js 로 BE API 시스템 구축하기
이번 글에서는 본격적으로 BE API 시스템을 만든 과정을 공유하고자 한다.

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