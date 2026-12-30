# samsung — 에이전트 규칙

공통 규칙은 `/ai/AGENTS.md`(= `/ai/CLAUDE.md`)를 따른다. 이 파일에는 이 프로젝트에만 해당하는 내용만 적는다.

- 소유/프로필: company / k8s-app
- 목적: 트래픽(RPS·에러율·지연, Gateway API·Cilium Hubble) 기반 Kubernetes 운영 오퍼레이터(Python kopf) + 대시보드

## 불변조건
- **CRD 원본은 `operator/crds/trafficpolicy.yaml`**(operator-architect 관리)이다. `operator/deploy/k8s/00-crd.yaml`은 배포용 사본이며, 스키마 변경 시 둘을 함께 고친다(어긋나면 안 됨).
- 오퍼레이터 안전장치는 약화하지 않는다: cooldown, hysteresis, 변경 폭 제한(`maxScaleStep`, min/maxReplicas clamp는 actuator에서 강제), idempotent patch, dry-run, `no_data`/`collection_failed` 스냅샷에서는 어떤 대응도 하지 않음.
- 오퍼레이터는 `-A` 모드(ClusterRole)지만 **쓰기(Deployment scale, HTTPRoute weight)는 각 CR의 `spec.target`에 명시된 리소스에만** 적용한다.
- 대시보드는 클러스터 API에 **조회(get/list/watch)만** 한다. 쓰기는 자기 볼륨(자격증명 파일 `/data`)에만 한다.
- Hubble 소스(`GATEWAY_IMPLEMENTATION=cilium-hubble`)의 rps는 연결수/윈도우초, error_rate는 비FORWARDED 비율이다(HTTP 지표 아님). latency/per_backend는 의도적으로 제공하지 않으며, 이 소스로 isolate_backend/reroute를 트리거하지 않는다(backendRef 매핑 불확실성에 따른 안전 설계).
- hubble CLI 버전은 클러스터 Cilium과 맞춰 `Dockerfile.dashboard`의 `HUBBLE_CLI_VERSION`으로 고정한다. `Dockerfile.dashboard`는 `hubble_client.py`를 반드시 COPY한다(누락 시 기동 즉시 ImportError).
- 대시보드 인증: 비밀번호는 PBKDF2 해시로만 저장, 세션은 HMAC 서명 쿠키, 비번·아이디 변경 시 세션 키 회전. 최초 로그인 사용자는 `/first-login`으로 보내고 변경 전 일반 화면과 보호 API(세션·Basic 모두)는 403으로 막는다. 기존 사용자의 비밀번호는 재설정하지 않는다.
- 공통 UI(메뉴·로그인·계정·비밀번호 변경·테마)는 `/ai/web-standard`를 재사용하고 생성물(예: `dashboard/first_login.py`)을 직접 고치지 않는다.

## 작업 범위와 금지
- **배포 경로: Argo CD Application `traffic-ops`가 `main`의 `operator/deploy/k8s`를 자동 동기화(prune + selfHeal)한다.** 따라서 main push는 곧 랩 배포다. 매니페스트·이미지 태그 변경은 feature 브랜치에서 만들고, main 반영은 대상(클러스터·네임스페이스·변경 내용)을 요약해 사용자 승인 후에만 한다.
- selfHeal 때문에 수동 `kubectl` 변경(예: 메모리 임시 상향)은 git 상태로 되돌려진다. 변경은 git으로만 한다. 검증 목적의 임시 변경도 랩 변경 승인 대상이다.
- 이미지는 `:latest`를 쓰지 않는다. 버전 또는 sha12 태그를 매니페스트에 고정한다.
- 대시보드 인증 Secret(`traffic-policy-dashboard-auth`)은 커밋하지 않는다. 값은 사용자가 직접 생성한다(`21-…secret.example.yaml.template`은 동기화되지 않는 예시).
- 인증 우회(파드 내 임시 세션 발급 등)로 로그인 후 화면을 확인하지 않는다. 실브라우저 확인은 사용자에게 맡긴다.
- 클러스터에 새 리소스(예: Gateway 메트릭 노출 설정, 테스트용 CR)를 만드는 것은 사용자 결정 후에만 한다. E2E 검증은 전용 네임스페이스(`traffic-ops-test`)에서 하고 끝나면 정리한다.
- Ralph Loop(무인 반복)는 QA PASS/FAIL처럼 성공 기준이 명확한 반복에만 쓰고 `--max-iterations`를 반드시 지정한다. 설계 판단이 필요한 작업에는 쓰지 않는다. `.claude/ralph-loop.local.md`는 로컬 상태 파일이다(gitignore).
- 하네스 에이전트(`.claude/agents`, `.claude/skills`)는 도메인 전문 에이전트로 유지한다. qa-engineer·operator-integration-qa는 공통 `qa`·`integrator` 기준과 `/ai/standards/20-deploy.md`를 우선한다.
- 이력(초기 범위, 현재는 대체): "대시보드는 읽기 전용·무JS" — 현재는 앱 내 폼 로그인·비밀번호 변경(자기 볼륨 쓰기)과 새로고침용 최소 인라인 JS를 허용한다. "`:latest` 이미지 + `rollout restart`, env 변경은 `kubectl apply` 먼저" — 현재는 Argo CD GitOps와 버전 태그로 대체.

## 구조와 명령
- 검증: `cd operator && pytest -q` (venv: `operator/.venv/bin/pytest`)
- 배포: Argo CD `traffic-ops` ← `operator/deploy/k8s` (`00-crd` → `10-operator` → `20-dashboard`). Helm 차트 `operator/deploy/helm/traffic-ops`는 미작성(STATUS 참조).
- 레지스트리: `registry.local.cloud:5000` (`traffic-policy-dashboard`, `k8s-traffic-operator`)
- 네임스페이스: `traffic-ops-system`(오퍼레이터), `traffic-policy-dashboard`(대시보드), `traffic-ops-test`(E2E 전용)
