# Docker & Infrastructure Security Rules

- **하드코딩 자격증명 금지**: `docker-compose*.yml`과 헬스체크(`-p password`) 및 스크립트에 비밀번호·키를 직접 쓰지 않습니다. `${VAR:?required}` + gitignored `.env` 또는 Docker Secrets를 사용합니다.
- **최소 권한 포트 노출**: 프로덕션에서 `db`(3306/41627), `redis`(39284), `backend`(28419) 포트를 외부 호스트에 공개하지 않습니다. 외부에는 `nginx`(80/443)만 노출하고 내부는 `app-tier` 네트워크로 통신합니다. 개발 시 호스트 접근이 필요하면 `127.0.0.1:`에 바인딩합니다.
- **컨테이너 하드닝**: 비루트 `USER` 실행, `no-new-privileges:true`, 불필요한 capability 제거를 권장하며 `/var/run/docker.sock` 마운트를 금지합니다.
- **Nginx/TLS 보안**: `server_tokens off;`, TLS 1.2+, HSTS/`X-Content-Type-Options`/`X-Frame-Options`/`Referrer-Policy` 헤더, `client_max_body_size` 제한을 적용하고 `certbot/conf` 개인키는 절대 커밋하지 않습니다.
- **CI/CD 보안**: GitHub Actions는 `@master` 대신 전체 커밋 SHA로 고정하고, SSH 비밀번호 대신 키 기반 인증과 최소 `permissions`를 사용합니다.
