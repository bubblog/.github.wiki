## 🙆🏻 이슈와 결론
임베딩을 요청할 게시글 정보(postId, title, content)에 대해 Spring Boot 서버 쪽에서 Redis로 Left Push를 진행하였더니 아래와 같은 결과가 나왔다.
<img width="1324" height="125" alt="스크린샷 2025-10-11 124251" src="https://github.com/user-attachments/assets/06bd6a24-241b-499b-9284-1474bb1f1bd3" />
  
물론 잘못된 결과는 아니다. 단순히 한글로 저장된 정보에 대해 인코딩된 형식일 뿐이다. 다만 AI서버가 메세지(게시글 정보)를 읽어들이고 임베딩을 진행하기 위해 디코딩 작업을 거쳐야 할 것이다.
  
이에 대해 AI서버 개발 팀원과 논의한 내용은 크게 아래와 같다.  
- 디코딩 작업을 하면 그만이지만, 혹시 모를 원본 데이터의 손실은 없을까?  
- 레디스 내에서 데이터의 구분을 위해 postId를 넘겨주니까 이 Id를 통해서 데이터베이스에 접근해 원본 데이터를 불러오면 되지 않을까?  
  
이를 종합하여 우리는 결론을 내렸다.  
1️⃣ 레디스로 게시글의 실제 정보를 푸시하여 저장하기 보다, 임베딩이 필요한 지, 필요하지 않은 지의 여부만을 기록한다.  
2️⃣ 임베딩 작업이 필요하면 true로, 임베딩 작업을 안해도 된다면 false로 저장한다.  
3️⃣ 값이 true여서 임베딩을 해야 한다면 postId를 읽어서 데이터베이스에 접근해 해당 정보를 불러와 임베딩을 진행하고 바로 pgvector로 저장한다.  
  
☑️ 임베딩 대상은 게시글의 **title**과 **content**이다.  
  
## 레디스에 저장될 정보
```bash
# 키 이름
embedding:queue

# 키 내부 데이터 (리스트)
# 확인 명령어
lrange embedding:queue 0 -1
1) "{\"postId\":28,\"title\":true,\"content\":false}"  # 최근에 삽입된 데이터
2) "{\"postId\":28,\"title\":false,\"content\":true}"
3) "{\"postId\":28,\"title\":true,\"content\":true}"   # 최초로 삽입된 데이터

# 선입선출(Queue)로 작동하기 위해
Spring Boot 서버에서 Left Push를 하고,
Ai서버(Node.js)는 Right Pop으로 데이터를 읽는다.
```

## Spring Boot 코드 예시
```java
// 프로듀서 클래스 (레디스에 레프트 푸시)
@Slf4j
@Service
@RequiredArgsConstructor
public class EmbeddingProducer {
    private final StringRedisTemplate redisTemplate;
    private final ObjectMapper objectMapper;

    private static final String QUEUE_KEY = "embedding:queue";

    public void sendEmbeddingRequest(Long postId, Boolean title, Boolean content) {
        try {
            Map<String, Object> message = Map.of(
                    "postId", postId,
                    "title", title,
                    "content", content
            );

            String json = objectMapper.writeValueAsString(message);
            redisTemplate.opsForList().leftPush(QUEUE_KEY, json);

            log.info("✅ [Redis] Sent embedding request for postId: {}", postId);
        } catch (JsonProcessingException e) {
            log.error("❌ Failed to serialize embedding request for post {}", postId, e);
            throw new CustomException(ErrorCode.SERIALIZATION_ERROR, e);
        }
    }
}

// BlogPostService.java 코드 중 일부
// 변경 전 값 저장
String oldTitle   = post.getTitle();
String oldContent = post.getContent();

// 변경 여부 판단
boolean titleChanged   = !Objects.equals(oldTitle, request.getTitle());
boolean contentChanged = !Objects.equals(oldContent, request.getContent());

post.update(
     request.getTitle(),
     request.getContent(),
     request.getSummary(),
     request.isPublicVisible(),
     request.getThumbnailUrl(),
     category
);

// 레디스 큐로 LPUSH
if(titleChanged || contentChanged){ embeddingProducer.sendEmbeddingRequest(post.getId(), titleChanged, contentChanged); }

return new BlogPostDetailDTO(post, categoryList, tags);
```