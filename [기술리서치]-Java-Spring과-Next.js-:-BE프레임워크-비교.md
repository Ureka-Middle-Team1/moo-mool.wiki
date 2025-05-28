# 시작하며
우리 팀은 초기 Java Spring 기반의 BE 구조를 고려했지만, FE 중심의 개발 속도, 팀의 기술스택, 요구 기능의 단순성을 종합적으로 고려해 [Next.js 기반의 API Route구조로 BE를 구축](https://github.com/Ureka-Middle-Team1/FE/wiki/%5B%EA%B8%B0%EC%88%A0%EB%A6%AC%EC%84%9C%EC%B9%98%5D-Next.js-BE-%EA%B5%AC%ED%98%84)하기로 결정했다. 특히 팀원 모두가 React및 TS에 익숙했기 때문에 FE와 BE을 하나의 프로젝트에서 통합적으로 관리할 수 있는 Nextjs가 생산성과 협업효율을 동시에 만족시킬 수 있는 선택이었다.<br/>
특히 백엔드 요구사항이 복잡한 도메인 로직보다는 외부 API 연동, 간단한 인증, CRUD 위주였기에 Next.js 환경에서 Prisma ORM을 활용한 데이터베이스 처리로 충분한 수준의 기능을 구현할 수 있었다. 이는 학습 및 유지보수 비용을 줄이고, 배포/테스트 효율을 극대화하는 데에도 긍정적으로 작용했다.

# Java Spring과 Next.js비교
## 1. ORM 측면 : Java의 MyBatis vs. Next.js의 Prisma
MyBatis는 SQL 중심의 Mapper기반 ORM으로 개발자가 직접 SQL을 작성하고 이를 XML혹은 어노테이션을 통해 객체와 매핑한다. 

```java
// MyBatis + Spring 예시
@PostMapping
public ResponseEntity<String> createPost(@RequestBody PostDto postDto) {
    postService.createPost(postDto);
}
```

```xml
<!-- PostMapper.xml -->
<insert id="insertPost">
    INSERT INTO posts (title, content) VALUES (#{title}, #{content})
</insert>
```
이는 복잡한 쿼리나 DB에 특화된 로직을 세밀하게 제어하는데 강점이 있으며, 대규모 기업 시스템에서 선호된다. 다만, 쿼리 작성과 매핑 설정에 대한 개발자 의존도가 높아 생산성과 유지보수 측면에서 부담이 있다.

반면 Prisma는 코드 기반으로 스키마를 선언하고 이를 통해 타입 안전성과 자동 쿼리 생성을 지원하는 ORM으로, SQL 추상화 수준이 높고 타입스크립트와 자연스럽게 통합되며 데이터 모델링 및 마이그레이션이 효율적이다. 이는 빠른 개발과 일관된 DB구조 유지에 유리하며 팀의 TS기반 프론트엔드 경험과도 잘 맞는다
```ts
// Next.js + Prisma 예시
const post = await prisma.post.create({
  data: { title, content },
});
```
결과적으로 우리는 빠른 개발과 통합된 기술스택을 우선시해 Prisma를 선택했다

## 2. 아키텍처 비교 : 계층형 vs. API 중심 구조
Java의 전형적인 계층형 아키텍처는 Controller -> Service -> Repository 구조로 명확하게 역할을 분리한다. 이는 대규모 시스템에 적합하며 테스트 유지보수 보안측면에서 유리하다. 그러나 초기 진입 장벽이 높고 간단한 기능 구현에도 코드가 분산되고 복잡해질 수 있다.
``` text
[Controller] → [Service] → [Mapper] → [DB]
````
반면, Nextjs의 API Route구조는 라우팅과 로직이 파일단위로 묶여있어, 엔드포인트 중심으로 구성된다. 복잡한 계층없이도 간단한 API기능을 빠르게 구현할 수 있으며 `page/api/*`폴더 만으로 Rest API를 구성할 수 있다는 점도 특징이다. 다만 규모가 커질 수록 모듈화 설계나 미들웨어 구성이 필요하다
```text
[API Route] → [Prisma Client] → [DB]
```
이처럼 구조적 간결함은 프로젝트 초기에 장점으로 작용했다.

# 게시글 작성 API 예제 비교
게시글을 작성하는 API를 각각 Java Spring과 Next로 구현해 Nextjs의 구조적 단순함을 느껴보자

## Java (Spring Boot + MyBatis)
``` java
// PostController.java
@RestController
@RequestMapping("/api/posts")
public class PostController {
    
    @Autowired
    private PostService postService;

    @PostMapping
    public ResponseEntity<String> createPost(@RequestBody PostDto postDto) {
        postService.createPost(postDto);
        return ResponseEntity.ok("Post created");
    }
}

// PostService.java
@Service
public class PostService {
    
    @Autowired
    private PostMapper postMapper;

    public void createPost(PostDto postDto) {
        postMapper.insertPost(postDto);
    }
}

// PostMapper.java (MyBatis 인터페이스)
@Mapper
public interface PostMapper {
    void insertPost(PostDto postDto);
}

// PostMapper.xml (SQL 정의)
<insert id="insertPost" parameterType="PostDto">
    INSERT INTO posts (title, content) VALUES (#{title}, #{content})
</insert>

// PostDto.java
@Data
public class PostDto {
    private String title;
    private String content;
}
```

## Nextjs (API Route + Prisma)
```ts
// pages/api/posts/index.ts
import { NextApiRequest, NextApiResponse } from 'next'
import { prisma } from '@/lib/prisma'

export default async function handler(req: NextApiRequest, res: NextApiResponse) {
  if (req.method === 'POST') {
    const { title, content } = req.body;

    const post = await prisma.post.create({
      data: { title, content },
    });

    return res.status(200).json(post);
  }

  return res.status(405).json({ error: 'Method not allowed' });
}
```

```ts
// prisma/schema.prisma
model Post {
  id        Int      @id @default(autoincrement())
  title     String
  content   String
  createdAt DateTime @default(now())
}

```

# 마무리하며
Java Spring은 대규모 시스템 구축에 적합한 안정성과 확장성을 갖춘 프레임워크로, 견고한 아키텍처 설계가 필요한 환경에서는 여전히 강력한 선택지다. 다만, 초기 설정과 구조가 복잡해 단기간 내에 빠르게 결과물을 도출해야 하는 프로젝트에서는 진입 장벽이 존재할 수 있다. 반면 Next.js는 프론트엔드와 백엔드를 통합해 빠르게 개발할 수 있는 환경을 제공하며, TypeScript 기반의 Prisma ORM과의 조합을 통해 비교적 가벼운 서비스 구조에 적합한 생산성과 유연성을 보여주었다.

우리 팀은 이번 프로젝트의 특성과 팀원들의 기술 역량을 고려해 Next.js를 선택했다. 이는 완벽한 정답이라기보다는 현재 상황에서 가장 효율적인 방향을 찾기 위한 실용적인 판단이었다. 앞으로 요구사항이 변화하거나 시스템이 확장되더라도, 지금의 구조를 바탕으로 점진적으로 보완해 나갈 수 있을 것이라 기대한다