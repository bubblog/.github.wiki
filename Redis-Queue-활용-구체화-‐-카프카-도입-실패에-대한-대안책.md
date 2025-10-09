### 구조
- Spring Boot(프로듀서) : 블로그 글 생성/수정 시, 임베딩 요청 데이터를 Redis 큐에 푸시
- Redis(메세지 큐) : 요청 데이터를 임시 저장하며, Node.js가 안전하게 가져갈 때까지 보관
- Node.js(컨슈머) : 큐에서 데이터를 꺼내 임베딩을 수행하고 결과를 저장

[Spring Boot] → LPUSH → [Redis List] → BRPOP → [Node.js]

---

### 간단 코드
**Spring Boot (Producer)**
```java
@Service
@RequiredArgsConstructor
public class EmbeddingProducer {
    private final StringRedisTemplate redisTemplate;
    private static final String QUEUE_KEY = "embedding:queue";

    public void sendEmbeddingRequest(BlogPost post) {
        Map<String, Object> message = Map.of(
            "postId", post.getId(),
            "title", post.getTitle(),
            "content", post.getContent()
        );

        String json = new ObjectMapper().writeValueAsString(message);
        redisTemplate.opsForList().leftPush(QUEUE_KEY, json); // LPUSH
    }
}
```

**Node.js(Consumer)**
```javascript
import Redis from 'ioredis';
const redis = new Redis({ host: 'redis', port: 6379 });

async function processEmbeddingQueue() {  // 비동기
  while (true) {
    // BRPOP: 큐에 데이터가 들어올 때까지 대기
    const result = await redis.brpop('embedding:queue', 0);
    const message = JSON.parse(result[1]);

    try {
      console.log(`[INFO] Processing embedding for post ${message.postId}`);
      await embedPost(message);
    } catch (err) {
      console.error(`[ERROR] Embedding failed for post ${message.postId}`, err);
      // 실패 시 백업 큐로 이동
      await redis.lpush('embedding:failed', JSON.stringify(message));
    }
  }
}

async function embedPost(data) {
  // 실제 임베딩 수행 로직
  // 예: OpenAI API 호출 → 결과 DB 저장
}

processEmbeddingQueue();
```

**Redis 명령어**
```bash
# Spring Boot → Redis에 메시지 적재
LPUSH embedding:queue '{"postId":123,"title":"Test","content":"..."}'

# Node.js → 메시지 소비 (없으면 대기)
BRPOP embedding:queue 0

# 실패 시 백업 큐로 이동
LPUSH embedding:failed '{"postId":123,"error":"API timeout"}'

LLEN embedding:queue      # 남은 작업 수
LLEN embedding:failed     # 실패 작업 수
```

**재시도**
```javascript
async function retryFailedJobs() {
  const failed = await redis.rpop('embedding:failed');
  if (failed) {
    const job = JSON.parse(failed);
    await redis.lpush('embedding:queue', JSON.stringify(job));
    console.log(`[RETRY] job ${job.postId} requeued`);
  }
}
setInterval(retryFailedJobs, 60_000); // 1분마다 재시도
```