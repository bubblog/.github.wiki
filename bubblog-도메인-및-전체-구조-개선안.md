현재 버블로그는 아래의 도메인, 배포 호스팅 서비스와 서버로 구동중이다.

## 발급한 도메인 
bubblog.kro.kr

## vercel 
- 프론트 엔드 Next.js -> vercel의 자동 도메인 사용

## aws 
### ec2 서버 1 

보안 그룹 
- 인바운드: https(443)port open

spring 블로그 백엔드 서버 가동 중(docker) port:8080 
- cors: https://bubblog-fe.vercel.app/ (vercel의 자동 도메인)
인증 인가(리프레시 토큰) 레디스 서버 가동 중(docker) port:6379(?)

**nginx**
- spring 블로그 백엔드 서버, ai 백엔드 서버 두개의 서버 리버스 프록시 
```
server {
    server_name bubblog.kro.kr;

    location /api/ {
        proxy_pass http://localhost:8080;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    location /ai/ {
        proxy_pass http://43.200.169.205:8000;

	# HTTP/1.1 으로 업그레이드 (지속적 연결)
        proxy_http_version 1.1;
        proxy_set_header Connection "";

        # 스트리밍 응답을 위해 버퍼링 해제
        proxy_buffering off;
        proxy_cache off;

        # 타임아웃 연장
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

...
```

### ec2 서버 2
보안 그룹 
- 인바운드: 8000 port **ec2 서버 1의 ip만!!!!!** 허용

ai 백엔드 서버 가동중 port:8000
**데이터 베이스** : pgvector 때문에 직접 구성

**즉, ec2서버 2는 ec2서버 1의 엔진엑스에 의한 http요청과 ec2서버의 spring서버의 http요청을 처리**

사용자 브라우저
 ├─ 접속: https://bubblog-fe.vercel.app (Vercel 자동 도메인)
 │    └─ API/AI 호출: https://bubblog.kro.kr/[api|ai]/*
 └─ 접속: https://bubblog.kro.kr (DNS → EC2-1 공인 IP)

EC2-1 (보안그룹 인바운드: 443)
 └─ Nginx (server_name: bubblog.kro.kr)
     ├─ /api/*  → http://127.0.0.1:8080 (Spring Backend, Docker)
     │            └─ Redis 6379 (Docker, 내부 전용)
     └─ /ai/*   → http://43.200.169.205:8000 (EC2-2의 AI Backend, Docker)
                  (SSE: proxy_buffering off, proxy_http_version 1.1 등 적용)

EC2-2 (보안그룹 인바운드: 8000, 소스 = EC2-1 IP만)
 ├─ AI Backend :8000 (Docker, SSE/스트리밍)
 └─ Postgres(pgvector) (내부 전용)

버블로그 시스템 아키텍처
아래 다이어그램은 사용자의 요청부터 시작하여 Vercel의 프론트엔드, AWS EC2 서버 1의 Nginx 리버스 프록시를 거쳐 각각의 백엔드 서버(Spring, AI)와 데이터베이스로 이어지는 전체적인 흐름을 보여줍니다.

아키텍처 상세 설명
사용자 (Client)

웹 브라우저를 통해 bubblog.kro.kr 도메인으로 버블로그 서비스에 접속합니다.

프론트엔드 (Vercel)

사용자의 요청은 가장 먼저 Vercel에 배포된 Next.js 프론트엔드 서버(bubblog-fe.vercel.app)에 도달합니다.

프론트엔드 애플리케이션은 비즈니스 로직 처리가 필요할 때 백엔드 API를 호출합니다. (/api/ 또는 /ai/ 경로)

도메인 및 라우팅 (bubblog.kro.kr)

프론트엔드에서 API를 호출하면, bubblog.kro.kr 도메인으로 요청이 전송됩니다.

이 도메인은 AWS EC2 서버 1의 IP를 가리키도록 설정되어 있습니다.

AWS EC2 서버 1 (게이트웨이/메인 서버)

보안 그룹에서는 HTTPS (443 포트) 요청만 허용하여 외부 통신을 암호화하고 보안을 강화합니다.

Nginx (리버스 프록시):

서버의 관문 역할을 하며, 443 포트로 들어온 모든 요청을 받습니다.

요청 경로(URI)에 따라 적절한 백엔드 서버로 요청을 전달(proxy pass)합니다.

/api/로 시작하는 요청은 내부의 Spring 백엔드 서버(http://localhost:8080)로 전달됩니다.

/ai/로 시작하는 요청은 EC2 서버 2의 AI 백엔드 서버(http://43.200.169.205:8000)로 전달됩니다. 스트리밍과 긴 처리 시간을 위해 버퍼링 해제 및 타임아웃 연장 설정이 되어 있습니다.

Spring 백엔드 서버 (Docker):

localhost:8080 포트에서 실행되며, 핵심 비즈니스 로직, 데이터 처리 등을 담당합니다.

https://bubblog-fe.vercel.app 도메인에 대해서만 CORS를 허용하여 지정된 프론트엔드와의 통신만 가능하도록 합니다.

필요시 EC2 서버 2의 AI 백엔드 서버와 직접 통신할 수 있습니다.

Redis 서버 (Docker):

localhost:6379 포트에서 실행되며, 인증/인가에 사용되는 리프레시 토큰 등을 저장하고 관리하여 상태 기반 인증을 효율적으로 처리합니다.

AWS EC2 서버 2 (AI/DB 서버)

보안 그룹 설정에 따라 오직 EC2 서버 1의 IP 주소에서 오는 8000 포트 요청만 허용됩니다. 이는 외부에서 AI 서버로 직접 접근하는 것을 차단하고 Nginx를 통한 우회 접속만 가능하게 하여 보안을 강화하는 중요한 설정입니다.

AI 백엔드 서버:

8000 포트에서 실행되며, AI 관련 기능(예: 자연어 처리, 추천 등)을 전문적으로 처리합니다.

pgvector를 사용하는 데이터베이스와 상호작용합니다.

데이터베이스 (PostgreSQL with pgvector):

AI 백엔드 서버가 사용하는 데이터베이스로, 벡터 임베딩 데이터를 효율적으로 저장하고 검색하기 위해 pgvector 확장이 설치되어 있습니다.

이러한 구조는 역할에 따라 서버를 분리하고 Nginx를 게이트웨이로 활용하여 트래픽을 효율적으로 관리하며, 보안 그룹을 통해 서버 간 접근을 제어하는 현대적인 웹 서비스 아키텍처의 좋은 예시
