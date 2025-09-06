⭐ 기존 방식 - WebClient로 AI 서버로 게시글 제목과 내용을 전달
⭐ 변경 방식 - 카프카 도입

### 카프카 도입
1️⃣ Kafka를 도커로 설치해 기존 프로젝트와 컴포즈한다.
- EC2 서버의 docker-compose.yml과 동일 위치에 있는 .env 파일에 KAFKA_HOST(kafka), KAFKA_PORT(9092), KAFKA_HOST_IP(EC2 서버 IP), SPRING_KAFKA_BOOTSTRAP_SERVERS(kafka:9092)를 추가한다.
- 두 서버(블로그 서버 & AI 서버) 각각 AWS 보안 그룹을 설정해준다.

2️⃣ docker-compose.yml 파일에 kafka 관련 내용을 추가한다.
- 스프링 부트 프로젝트에서는 다음과 같은 이유로 docker-compose.yml 파일을 로컬용과 운영용으로 구분했다.
-- Spring Boot에 대한 실행이 로컬에서는 IDE로 직접 실행하지만, 운영환경에서는 Docker 컨테이너로 실행함.
-- 카프카 통신이 로컬에서는 localhost로 외부 통신 가능하게 하기 위해서, 운영환경에서는 고유 IP로 외부 통신하므로.

3️⃣ `spring-kafka` 의존성 추가

'''java
implementation 'org.springframework.kafka:spring-kafka'
'''

4️⃣ 카프카 프로듀서 설정 클래스 작성 (KafkaProducerConfig)

5️⃣ 카프카 프로듀서 서비스 작성 (KafkaProducerService)

'''java
@Slf4j
@Service
@RequiredArgsConstructor
public class KafkaProducerService {

    private final KafkaTemplate<String, Object> kafkaTemplate;

    // 메시지를 지정된 토픽으로 보내는 메서드
    public void sendMessage(String topic, Object message) {
        log.info("Sending message to Kafka topic: {}, message: {}", topic, message);
        kafkaTemplate.send(topic, message);
    }
}
'''

6️⃣ BlogPostService 코드에서 게시글 생성/수정 부분을 리팩토링
- 토픽 이름을 지정
- 기존 webclient 전송 로직을 지우고 Kafka Producer 호출
'''java
// 제목과 내용 임베딩 요청 메세지 생성
EmbeddingRequestKafkaDTO titleRequest = new EmbeddingRequestKafkaDTO(post.getId(), post.getTitle(), EmbeddingType.TITLE);
EmbeddingRequestKafkaDTO contentRequest = new EmbeddingRequestKafkaDTO(post.getId(), post.getContent(), EmbeddingType.CONTENT);

// 메세지 발송
kafkaProducerService.sendMessage(KAFKA_TOPIC, titleRequest);
kafkaProducerService.sendMessage(KAFKA_TOPIC, contentRequest);
'''

7️⃣ 컨테이너 실행 및 확인
'''bash
docker-compose -f docker-compose.local.yml up -d
'''

### 카프카 내용 확인
스크립트 명령어로 확인
- `docker exec -it bubblog-local-kafka bash`
- `kafka-console-consumer.sh --topic Embedding-Request-Topic --from-beginning --bootstrap-server localhost:9092`
[결과 확인]
<img width="1120" height="114" alt="image" src="https://github.com/user-attachments/assets/449c59f0-186d-4743-8949-79ea9c2be01e" />