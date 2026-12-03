# Codex Operational Checklist — HeyDoctor Docker & Infra

상세 인프라 컨벤션 및 보안 규칙은 루트의 `AGENTS.md`를 따릅니다.

- **일관성**: 베이스 이미지 버전 고정(`:latest` 금지), 환경별 Compose 분리, 헬스체크/영속 볼륨 구성, `set -euo pipefail` 쉘 스크립트, `nginx -t` 검증.
- **보안**: 하드코딩 비밀번호·키 금지(`${VAR:?required}` + `.env`), 프로덕션 `db`/`backend` 호스트 포트 노출 금지, `certbot/conf` 커밋 금지, Nginx 보안 헤더 및 `server_tokens off`, GitHub Actions SHA 고정 + SSH 키 인증.
- **검증**: 수정 후 `docker compose config --quiet` 및 `bash -n init-letsencrypt.sh`로 구문 유효성을 확인합니다.
