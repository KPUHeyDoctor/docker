# Docker & Infrastructure Conventions

- **Dockerfile**: `:latest` 태그를 금지하고 명시적 버전 태그(예: `nginx:1.27-alpine`)로 고정합니다. 레이어 캐싱 순서를 지키고 `.dockerignore`로 민감/불필요 파일을 제외합니다.
- **Docker Compose**: 프로덕션(`docker-compose.yml`)과 개발(`docker-compose_dev.yml`) 설정을 분리하고, 로컬 전용 옵션(`platform: linux/amd64` 등)을 프로덕션 파일에 두지 않습니다.
- **헬스체크 & 영속성**: 주요 서비스에 `healthcheck`와 `depends_on: condition: service_healthy`를 사용하고, 프로덕션 `db`는 명명된 볼륨으로 데이터를 영속화합니다.
- **Nginx**: 변경 후 `nginx -t` 검증을 원칙으로 하며, 주석 처리된 레거시 블록을 정리합니다.
- **쉘 스크립트**: `#!/usr/bin/env bash`, `set -euo pipefail`, 변수 큰따옴표 감싸기(`"$var"`), `bash -n` 구문 검증을 준수합니다.
- **Git Submodule**: 원격에 푸시된 유효 커밋 SHA만 참조하도록 관리합니다.
