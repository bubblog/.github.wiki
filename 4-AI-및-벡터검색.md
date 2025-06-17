블로그 글을 가져오는 sql문 테스트

1. 유저 아이디로 먼저 필터링 후 조인
```
-- CTE-based version
EXPLAIN ANALYZE
WITH
  query_vec AS (
    SELECT embedding AS q_vec
    FROM post_title_embeddings
    LIMIT 1
  ),
  filtered_posts AS (
    SELECT
      id        AS post_id,
      title     AS post_title
    FROM blog_post
    WHERE user_id = '4fd1a59d-0eeb-4fab-b75c-2ad40356b5ad'
  )
SELECT
  fp.post_id,
  fp.post_title,
  pc.content    AS post_chunk,
  (
    0.7 * (1.0 / (1.0 + (pc.embedding <-> qv.q_vec)))
  + 0.3 * (1.0 / (1.0 + (pte.embedding <-> qv.q_vec)))
  )             AS similarity_score
FROM filtered_posts fp
JOIN post_chunks pc
  ON pc.post_id = fp.post_id
JOIN post_title_embeddings pte
  ON pte.post_id = fp.post_id
CROSS JOIN query_vec qv
ORDER BY similarity_score DESC
LIMIT 5;
```
2. 조인후 유저 아이디로 필터링
```
-- “Brute‐force” join version
EXPLAIN ANALYZE
WITH query_vec AS (
    SELECT embedding AS q_vec
    FROM post_title_embeddings
    LIMIT 1
)
SELECT
  bp.id           AS post_id,
  bp.title        AS post_title,
  pc.content      AS post_chunk,
  (
    0.7 * (1.0 / (1.0 + (pc.embedding <-> qv.q_vec)))
  + 0.3 * (1.0 / (1.0 + (pte.embedding <-> qv.q_vec)))
  )                AS similarity_score
FROM blog_post bp
JOIN post_chunks pc
  ON pc.post_id = bp.id
JOIN post_title_embeddings pte
  ON pte.post_id = bp.id
CROSS JOIN query_vec qv
WHERE bp.user_id = '4fd1a59d-0eeb-4fab-b75c-2ad40356b5ad'
ORDER BY similarity_score DESC
LIMIT 5;
```

본문 임베딩 청크(post_chunks): 30개, 제목 청크(post_title_embeddings): 9개 기준
1. Planning Time: 0.469 ms
   Execution Time: 0.365 ms
2. Planning Time: 0.436 ms
   Execution Time: 0.266 ms

예상 원인: 글의 개수가 적어서 필터링을 전부 완료 후 쿼리 결과를 이용해 연산하므로 한번에 계산하는 2번 방식에 비해 초기 오버헤드가 발생해 1번이 더 느린 것 같음

추가 정보: postgreSQL 에서는 CTE를 기본적으로 독립된 블록으로 간주해서, 내부 쿼리 결과를 한 번 완전히 계산한 뒤 외부와 합칩니다.
조인의 경우 WHERE 절 조건과 조인 순서를 자유롭게 조정해 더 효율적인 실행 계획을 세울 수 있습니다. 불필요한 중간 결과를 만들지 않으므로, CTE에 비해 오버헤드가 줄어듭니다.
지금처럼 데이터 양이 크지 않은 상황에서는 CTE의 “준비·결과 저장” 오버헤드(메모리 할당, 내부 스캔 등)가 실행 시간에 비해 상대적으로 크게 느껴집니다.

------
추후 추가 예정