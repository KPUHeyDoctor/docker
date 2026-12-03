# GEMINI.md — HeyDoctor Docker & Infra

이 프로젝트의 핵심 인프라 컨벤션 및 보안 규칙은 `AGENTS.md`에 정의되어 있습니다. 작업 전 반드시 `AGENTS.md` 및 `.gemini/rules/`의 규칙을 준수하세요.

@AGENTS.md

## Gemini / Antigravity 추가 지침
- `.gemini/rules/code-conventions.md`와 `.gemini/rules/security.md`의 세부 기준을 함께 준수합니다.
- 하드코딩된 DB 비밀번호, 프로덕션 DB/백엔드 포트 노출, `:latest` 베이스 이미지, `@master` GitHub Actions 등 보안 위험이 수정 범위에 있으면 안전하게 개선하거나 사용자에게 명확히 안내합니다.
- 변경 완료 전 `docker compose config --quiet` 및 `bash -n`으로 구문 오류 여부를 검증합니다.
