# samsung

@AGENTS.md

공통 규칙: `/ai/CLAUDE.md`(자동 적용) · 현재 상태: [docs/STATUS.md](docs/STATUS.md)

## 빠른 명령
- 검증: `cd operator && pytest -q`
- 표준 검사: `/ai/scripts/hub check samsung`

## 하네스: Kubernetes 트래픽 기반 자동운영 오퍼레이터

**목표:** Pod의 CPU/메모리가 아닌 서비스 트래픽(RPS/에러율/지연시간, Gateway API 기반)을 기준으로 스케일링·장애감지·라우팅제어·이상탐지를 자동 수행하는 Python kopf 오퍼레이터를 5인 에이전트 팀으로 구축·유지보수한다.

**트리거:** 이 오퍼레이터 관련 작업 요청 시 `k8s-traffic-ops-orchestrator` 스킬을 사용하라. 단순 질문은 직접 응답 가능.

- 팀: operator-architect, metrics-collector-dev, policy-engine-dev, actuator-dev, qa-engineer + 오케스트레이터 스킬(`.claude/agents`, `.claude/skills`). 플러그인 활성화는 `.claude/settings.json`(harness, ralph-loop).
- qa-engineer·operator-integration-qa는 공통 `/ai/claude/agents/qa.md`·`integrator.md`와 `/ai/standards/20-deploy.md`를 우선한다.
- 하네스 작업 결과가 매니페스트·이미지 태그 변경을 포함하면 main 반영(= Argo CD 자동 배포) 전에 사용자 승인을 받는다(AGENTS.md).

**변경 이력:** 하네스 변경 이력 표(2026-07-19 ~ 2026-11-23, 33건)는 [docs/CHANGELOG.md](docs/CHANGELOG.md)로 옮겼다. 새 이력은 그 파일 맨 위에 추가한다.
