# CLAUDE.md — HeyDoctor Docker & Infra

이 프로젝트의 전체 인프라 컨벤션 및 보안 규칙은 `@AGENTS.md`를 단일 진실 공급원(SSoT)으로 따릅니다.

@AGENTS.md

## Claude Code 추가 규칙
- 세부 규칙은 `.claude/rules/code-conventions.md`와 `.claude/rules/security.md`에 분리되어 있으며, 수정 시 `AGENTS.md`와 일관성을 유지합니다.
- `.env*`, 인증서/키 파일(`certbot/conf/**`, `*.pem`, `*.key`) 읽기 및 파괴적 명령(`docker system prune`, `docker compose down -v`, `rm -rf`, `git push --force`)은 `.claude/settings.json` 정책에 따라 차단됩니다.
- 변경 후 `docker compose config --quiet` 및 `bash -n`으로 설정 유효성을 검증한 뒤 보고합니다.
