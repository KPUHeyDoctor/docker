# HeyDoctor Docker & Infrastructure - AI Agent & Engineering Guide

이 문서는 `docker` 인프라 레포지토리의 **단일 진실 공급원(Single Source of Truth)** 개발·운영 규칙입니다. 모든 AI 코딩 에이전트(Claude Code, Codex, Gemini/Antigravity)와 개발자는 Docker Compose, Dockerfile, Nginx, 쉘 스크립트, CI/CD 워크플로우 변경 시 본 규칙을 준수해야 합니다.

---

## 1. 프로젝트 개요 및 인프라 구성

- **Orchestration**: Docker Compose (`docker-compose.yml`, `docker-compose_dev.yml`)
- **Services**:
  - `nginx`: 리버스 프록시(`/api/` → `backend:28419`), SPA 정적 파일 서빙(`/var/www/frontend`), TLS 종료(Let's Encrypt)
  - `certbot`: Let's Encrypt 인증서 발급 및 자동 갱신 (`init-letsencrypt.sh`)
  - `frontend`, `backend`: Git Submodules (`.gitmodules`)
  - `db`: MySQL 데이터베이스 (`app-tier` 브리지 네트워크)
- **CI/CD**: `.github/workflows/deploy.yml`

### 주요 검증 명령어
```bash
docker compose -f docker-compose.yml config --quiet
docker compose -f docker-compose_dev.yml config --quiet
bash -n init-letsencrypt.sh
git submodule status
```

---

## 2. 인프라 코드 컨벤션 (Infrastructure Conventions)

### 2.1 Dockerfile 작성 규칙
- **베이스 이미지 버전 고정**: `FROM nginx:latest` 같은 `:latest` 태그 사용을 금지합니다. 반드시 명시적 버전 태그(가능하면 digest 포함, 예: `nginx:1.27-alpine`)로 고정합니다.
- **레이어 캐싱 및 경량화**: 의존성 manifest(`package*.json`, `requirements.txt`)를 소스 코드보다 먼저 `COPY`하고, 빌드 산출물만 최종 이미지에 포함하는 멀티 스테이지 빌드를 우선합니다.
- **`.dockerignore` 관리**: `.git`, `.env*`, `certbot/conf`, `node_modules`, `__pycache__`, 로컬 키/인증서가 빌드 컨텍스트에 포함되지 않도록 유지합니다.

### 2.2 Docker Compose 구성 규칙
- **환경 분리**: 프로덕션(`docker-compose.yml`)과 로컬 개발(`docker-compose_dev.yml` 또는 override)을 명확히 분리합니다. 로컬 Mac 전용 설정(`platform: linux/amd64` 등)은 프로덕션 파일에 두지 않습니다.
- **헬스체크 및 시작 순서**: `db`, `backend`, `nginx`에 신뢰할 수 있는 `healthcheck`를 정의하고, `depends_on`에는 `condition: service_healthy`를 사용합니다.
- **데이터 영속성**: 프로덕션 `db` 서비스는 반드시 명명된 볼륨(`mysql-data:/var/lib/mysql`)을 마운트하여 컨테이너 재생성 시 데이터가 유실되지 않도록 합니다.
- **재시작 정책 및 로그 관리**: 상시 실행 서비스에는 `restart: unless-stopped`와 로그 로테이션(`logging.options.max-size`, `max-file`) 설정을 권장합니다.

### 2.3 Nginx, 쉘 스크립트, Submodules
- **Nginx (`nginx/nginx.conf`)**: 변경 후 반드시 `nginx -t`로 문법을 검증합니다. 미사용 주석 블록을 정리하고, HTTP→HTTPS 리다이렉트·ACME 챌린지·`/api/` 프록시·SPA fallback 구성을 명확히 유지합니다.
- **쉘 스크립트 (`*.sh`)**: `#!/usr/bin/env bash`와 `set -euo pipefail`을 사용하고, 모든 변수 확장을 큰따옴표(`"$var"`)로 감싸며, 실행 전 `bash -n` (및 가능하면 `shellcheck`)으로 검증합니다.
- **Git Submodule**: `frontend`/`backend` 서브모듈 포인터를 갱신할 때는 원격에 푸시된 커밋 SHA인지 확인하고, 의도치 않은 서브모듈 dirty 상태를 커밋하지 않습니다.

---

## 3. 보안 및 안전 인프라 규칙 (Security & Safety Rules)

### 3.1 시크릿 및 자격증명 보호 (Zero Hardcoded Secrets)
- **평문 비밀번호 하드코딩 금지**: `docker-compose*.yml`의 `MYSQL_PASSWORD`, `MYSQL_ROOT_PASSWORD` 등에 `'password'` 같은 평문 자격증명을 절대 기록하지 않습니다.
- **환경변수/시크릿 주입**: `${MYSQL_PASSWORD:?MYSQL_PASSWORD is required}` 형태로 `.env`(gitignored) 또는 Docker Secrets에서 주입하고, 저장소에는 더미 값만 담긴 `.env.example`을 제공합니다.
- **프로세스 목록 노출 방지**: 헬스체크 명령에 `-p password`처럼 CLI 인자로 비밀번호를 직접 전달하지 않습니다(`MYSQL_PWD` 환경변수 또는 my.cnf 활용).
- **인증서 개인키 보호**: `certbot/conf` 및 `*.pem`, `*.key` 파일은 `.gitignore`와 `.dockerignore`에 등록하여 절대 커밋하거나 이미지에 복사하지 않습니다.

### 3.2 최소 권한 네트워크 노출
- **내부 서비스 포트 외부 노출 금지**: 프로덕션 `docker-compose.yml`에서 `db`(`3306`/`41627`), `redis`(`39284`), `backend`(`28419`)의 호스트 공개(`0.0.0.0`) 포트 매핑을 금지합니다. 외부에는 오직 `nginx`(`80`, `443`)만 노출하고, 내부 통신은 `app-tier` 네트워크를 통해서만 수행합니다.
- 로컬 개발(`docker-compose_dev.yml`)에서 호스트 접근이 필요한 경우에도 `127.0.0.1:41627:3306`, `127.0.0.1:28419:28419`처럼 루프백에 바인딩합니다.

### 3.3 컨테이너 하드닝
- 가능한 모든 애플리케이션 컨테이너는 비루트 사용자(`USER`)로 실행하고, 불필요한 Linux capability 제거(`cap_drop: [ALL]`) 및 `security_opt: [no-new-privileges:true]` 적용을 권장합니다.
- 호스트의 `/var/run/docker.sock`이나 민감한 루트 경로를 컨테이너에 마운트하지 않습니다.

### 3.4 Nginx & TLS 보안
- `server_tokens off;`를 유지하여 Nginx 버전을 숨깁니다.
- 보안 응답 헤더를 설정합니다: `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`.
- TLS 1.2 이상만 허용하고, 업로드 크기 제한(`client_max_body_size`) 및 적절한 프록시 타임아웃/버퍼 한도를 명시합니다.

### 3.5 CI/CD (GitHub Actions) 보안
- **액션 버전 고정**: `@master`나 구버전 메이저 태그(`appleboy/ssh-action@master`, `actions/checkout@v2`) 대신 최신 안정 릴리스의 **전체 커밋 SHA**로 고정합니다.
- **SSH 인증 강화**: 비밀번호 기반 SSH(`password`) 대신 SSH 개인키(`key` + 전용 배포 계정) 인증을 사용합니다.
- **최소 권한**: `permissions:`를 필요한 최소 범위로 제한하고, 워크플로우 로그에 시크릿이 출력되지 않도록 합니다.

---

## 4. 작업 전후 체크리스트

1. `docker-compose*.yml`, `nginx.conf`, 스크립트에 하드코딩된 비밀번호/키/이메일이 없는가?
2. 프로덕션에서 `db`/`backend` 포트가 외부에 노출되지 않았는가?
3. 모든 Dockerfile 베이스 이미지와 GitHub Actions가 고정 버전을 사용하는가?
4. `docker compose config --quiet` 및 `bash -n` 검증을 통과했는가?
5. 파괴적 작업(`docker compose down -v`, `docker system prune -a`)이 사용자 명시 승인 없이 실행되지 않는가?
