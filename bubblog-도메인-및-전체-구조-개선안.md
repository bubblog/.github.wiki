현재 버블로그는 아래의 도메인, 배포 호스팅 서비스와 서버로 구동중이다.
## 발급한 도메인 
bubblog.kr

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
`server {`
    `server_name bubblog.kro.kr;`

    `location /api/ {`
        `proxy_pass http://localhost:8080;`

        `proxy_set_header Host $host;`
        `proxy_set_header X-Real-IP $remote_addr;`
        `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`
        `proxy_set_header X-Forwarded-Proto $scheme;`
    `}`

    `location /ai/ {`
        `proxy_pass http://43.200.169.205:8000;`

	`# HTTP/1.1 으로 업그레이드 (지속적 연결)`
        `proxy_http_version 1.1;`
        `proxy_set_header Connection "";`

        `# 스트리밍 응답을 위해 버퍼링 해제`
        `proxy_buffering off;`
        `proxy_cache off;`

        `# 타임아웃 연장`
        `proxy_read_timeout 3600s;`
        `proxy_send_timeout 3600s;`

        `proxy_set_header Host $host;`
        `proxy_set_header X-Real-IP $remote_addr;`
        `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`
        `proxy_set_header X-Forwarded-Proto $scheme;`
    `}`

`...`


### ec2 서버 2
보안 그룹 
- 인바운드: http(80) port **ec2 서버 1의 ip만!!!!!** 허용

ai 백엔드 서버 가동중 port:8000
**데이터 베이스** : pgvector 때문에 직접 구성

**즉, ec2서버 2는 ec2서버 1의 엔진엑스에 의한 http요청과 ec2서버의 spring서버의 http요청을 처리**

