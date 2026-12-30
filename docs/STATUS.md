# STATUS — samsung
갱신: 2026-12-30 · 역할: integrator · 브랜치: feature/standardize-2026-12

## 현재
- 오퍼레이터(kopf, `cilium-hubble` 소스)와 대시보드가 Argo CD `traffic-ops`로 랩에 상시 배포 중. 최초 로그인 비밀번호 변경 강제·공통 계정/페이지 권한·Web Standard 적용 완료(71b04d6, c09a9e8).
- 2026-12-30 /ai 공통 표준 문서 정규화(이 브랜치).

## 다음
- [ ] CRD와 컨트롤러 적용 순서를 정의한다: `operator/deploy/k8s`의 `00-crd` → `10-operator` → `20-dashboard`를 Argo CD sync-wave(또는 Helm hook)로 명시하고, CRD 원본(`operator/crds/trafficpolicy.yaml`)과 배포 사본의 일치를 검사한다.
- [ ] 최초 로그인 변경 전 정책 쓰기 차단: 비밀번호 변경 전 세션·Basic 모두 정책 관리(쓰기) API가 403인지 회귀 테스트로 고정한다. 내장 UI를 `/ai/web-standard` 원본과 대조한다.
- [ ] 미병합 `feature/traffic-operator-memory-request`(+1, 6077fde: 오퍼레이터 memory requests 64Mi→128Mi, 관측 p95 111Mi) 정리 — main 반영 시 Argo CD로 랩 배포되므로 사용자 승인 후 병합, 불필요하면 삭제.
- [ ] Helm 차트 `operator/deploy/helm/traffic-ops` 작성(`values.yaml`, `values-lab.yaml`), `helm lint`·`helm template -f values-lab.yaml` 통과, 기존 `operator/deploy/k8s` 렌더와 동등성 검사.
- [ ] 이미지 태그를 표준 `registry.local.cloud:5000/samsung/<component>:<git-sha12>`로 전환(현재 `traffic-policy-dashboard:ws-login-71b04d6c0867`, `k8s-traffic-operator:v0.1.0`).
- [ ] 승인된 Gitea에 배포 원본을 버전 관리하고 `operator/deploy/argocd`의 소스·revision·values를 연결해 렌더 및 동기화 차이를 검증한다.
- [ ] 공통 UI 갱신 후 계정·페이지 권한 및 테마 회귀를 확인한다.

## 막힘
- 로컬 main이 origin보다 2커밋 앞섬(71b04d6, c09a9e8 미push). main push = Argo CD 자동 배포이므로 사용자 승인 대기.
- `feature/traffic-operator-memory-request` 병합 여부 사용자 결정 대기.
- 로그인 후 화면의 실브라우저 확인은 사용자 몫(인증 우회 금지, 2026-11-23 미검증).
- Gateway 메트릭 미노출(nginx Gateway Fabric)·Prometheus의 앱 네임스페이스 미스크랩으로 Gateway 소스 정책은 `no_data` — 클러스터 설정 변경은 사용자 결정 필요.

## 최근 검증
- 2026-12-30 `/ai/scripts/hub check samsung --at <worktree>` → 문서 오류 0 (Helm 차트 없음 오류 1은 범위 밖, 위 다음 항목)
- 2026-12-30 `cd operator && pytest -q` → NOT RUN (문서만 변경)
- 2026-11-23 상태 점검: Argo CD `traffic-ops` Synced/Healthy, pytest 274 PASS (docs/CHANGELOG.md)

## 상세
- 구 표준 블록(2026-12-22) 체크리스트 완료 항목: [x] 신규 로컬 계정의 변경 의무, 변경 전 접근 차단, 변경 후 재로그인을 격리 환경에서 검증(`bash /ai/web-standard/tests/first_login_services/run.sh`, 브라우저 회귀는 `browser_e2e.cjs`).
- 관련 문서: [docs/CHANGELOG.md](CHANGELOG.md)(하네스 변경 이력), `_workspace/01_architect_design.md`, `_workspace/qa_report.md`.
- 참고: `.claude/ralph-loop.local.md`는 오래된 Ralph Loop 상태 파일(gitignore, 미추적)로 그대로 둠.
