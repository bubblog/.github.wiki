현재 버블로그는 아래의 도메인, 배포 호스팅 서비스와 서버로 구동중이다.

## 발급한 도메인 
bubblog.kro.kr
이 도메인은 AWS EC2 서버 1의 IP를 가리키도록 설정

## vercel 
- 프론트 엔드 Next.js -> vercel의 자동 도메인 사용

## aws 
### ec2 서버 1 

보안 그룹 
- 인바운드: https(443)port open
HTTPS (443 포트) 요청만 허용하여 외부 통신을 암호화하고 보안을 강화

spring 블로그 백엔드 서버 가동 중(docker) port:8080 
- cors: https://bubblog-fe.vercel.app/ (vercel의 자동 도메인)
- EC2 서버 2의 AI 백엔드 서버와 직접 통신
인증 인가(리프레시 토큰) 레디스 서버 가동 중(docker) port:6379(?)

**nginx**
- spring 블로그 백엔드 서버, ai 백엔드 서버 두개의 서버 리버스 프록시 
서버의 관문 443 포트로 들어온 모든 요청 처리

요청 경로(URI)에 따라 적절한 백엔드 서버로 요청을 전달(proxy pass)

/api/로 시작하는 요청은 내부의 Spring 백엔드 서버(http://localhost:8080)로 전달

/ai/로 시작하는 요청은 EC2 서버 2의 AI 백엔드 서버(http://43.200.169.205:8000)로 전달, 스트리밍과 긴 처리 시간을 위해 버퍼링 해제 및 타임아웃 연장 설정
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

보안 그룹 설정에 따라 오직 EC2 서버 1의 IP 주소에서 오는 8000 포트 요청만 허용
이는 외부에서 AI 서버로 직접 접근하는 것을 차단하고 Nginx를 통한 우회 접속만 가능하게 하여 보안을 강화하는 중요한 설정

ai 백엔드 서버 가동중 port:8000
**데이터 베이스** : pgvector 때문에 직접 구성

**즉, ec2서버 2는 ec2서버 1의 엔진엑스에 의한 http요청과 ec2서버의 spring서버의 http요청을 처리**

```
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
```

# 개선안

## 서브 도메인 
bubblog.kro.kr를 

프론트: bubblog.kro.kr
백엔드: api.bubblog.kro.kr
Ai서버: ai.bubblog.kro.kr

