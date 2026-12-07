# Bams Commands — 통합 파이프라인 + 부서별 스킬 허브 (v1.3.0)

9부서 37에이전트(총괄 1 + 8부서 36)와 브라우저/배포 스킬을 조합한 통합 워크플로우입니다.
v1.1.0: 전체 파이프라인 병렬화 최적화 — 약 30% 타임라인 단축.

## 진입점 매트릭스 (5초 결정표)

| 상황 | 커맨드 | 조건 (1줄 판별) |
|------|--------|----------------|
| 버그 수정 | `/bams:hotfix <버그>` (1건) · `/bams:dev <hotfix 목록>` (다건) | 재현 가능한 실패 1건이면 hotfix, 여러 이슈 묶음이면 dev |
| 신규 기능 개발 | `/bams:feature <설명>` 또는 `/bams:plan` → `/bams:dev` | 즉시 풀 사이클이면 feature, 계획만 먼저면 plan → dev |
| 코드 리뷰 | `/bams:review <target>` (게이트 포함) · `/bams:deep-review` (구조+Codex 심층) | 릴리스 게이트 판정까지 필요하면 review, 구조적 리뷰·Codex까지 포함한 심층 조사면 deep-review |
| 계획 수립 | `/bams:plan <피처>` | 구현 없이 PRD/spec/tasks 문서만 작성 |

> 힌트: `--minimal` (dev/feature/hotfix) 플래그로 초경량 변경(<3파일, ±30줄)을 축약 실행

## 기본 명령어

| 명령어 | 설명 |
|--------|------|
| `/bams:init` | 프로젝트 초기화 — .crew/ 워크스페이스 + 배포 환경 셋업 |
| `/bams:plan <피처>` | PRD + 기술 설계 + 태스크 분해 |
| `/bams:sprint <plan\|status\|close>` | 스프린트 플래닝, 관리, 진행 상황 추적 |
| `/bams:dev <피처>` | 멀티에이전트 풀 개발 파이프라인 |
| `/bams:debug <버그>` | 버그 분류 → 수정 → 회귀 테스트 |

## 워크플로우 명령어

| 명령어 | 설명 | 단계 |
|--------|------|------|
| `/bams:feature <기능>` | 풀 피처 개발 사이클 (기획→구현→검증→배포→마무리) | 13단계 |
| `/bams:hotfix <버그>` | 버그 핫픽스 빠른 경로 | 5단계 |
| `/bams:deep-review` | 다관점 심층 코드 리뷰 | 3단계 |
| `/bams:security` | 보안 감사 (OWASP/STRIDE) | 2~3단계 |
| `/bams:performance <url>` | 성능 측정/최적화 | 1~3단계 |
| `/bams:weekly` | 주간 루틴 (스프린트+회고) | 4단계 |
| `/bams:qa <url> [--audit ui,a11y,perf\|all]` | 브라우저 QA — 탐색 모드(기본, 흐름을 따라가며 결함 탐색) / 감사 모드(`--audit`, UI·A11Y·PERF를 스크립트 증거로 측정, 엔진 `qa-audit`) | 3단계 |
| `/bams:ship` | PR 생성 + 머지 | 3단계 |
| `/bams:deploy` | 배포 (Land & Deploy) | 4단계 |
| `/bams:issues <setup\|file\|status>` | Linear 이슈 등록 — 리뷰·QA 지적을 ezar-linear 규칙으로 초안 확인 후 등록 | 1~2단계 |

## 부서별 스킬 허브

| 명령어 | 부서 | 에이전트 |
|--------|------|----------|
| `/bams:planning` | 기획부서 | product-strategy, business-analysis, ux-research, project-governance |
| `/bams:engineering` | 개발부서 | frontend-engineering, backend-engineering, platform-devops, data-integration |
| `/bams:evaluation` | 평가부서 | product-analytics, experimentation, performance-evaluation, business-kpi |
| `/bams:qc` | QA부서 | qa-strategy, automation-qa, defect-triage, release-quality-gate |

## 전체 에이전트 (20개)

### 총괄팀
- `pipeline-orchestrator` — 파이프라인 생명주기 총괄, 단계 전환 판단, 롤백 결정
- `cross-department-coordinator` — 부서 간 의존성 관리, 갈등 해결, 핸드오프 조율
- `resource-optimizer` — 모델 선택, 병렬화 전략, 비용/속도 밸런싱

### 기획부서
- `product-strategy` — 비전 정의, 로드맵 우선순위, 이해관계자 정렬
- `business-analysis` — 요구사항 도출, 기능 명세, 범위 분해
- `ux-research` — 사용자 조사 계획, 여정 매핑, 사용성 리뷰
- `project-governance` — 딜리버리 계획, 리스크 관리, 상태 거버넌스

### 개발부서
- `frontend-engineering` — UI 컴포넌트, 클라이언트 플로우, 프론트 품질
- `backend-engineering` — API 계약, 도메인 로직, 데이터 정합성
- `platform-devops` — IaC 관리, CI/CD 오케스트레이션, 관측성/인시던트
- `data-integration` — 이벤트 트래킹, 외부 시스템 연동

### 평가부서
- `product-analytics` — KPI 정의, 퍼널 분석, 릴리즈 영향 분석
- `experimentation` — 실험 설계, 계측, 결과 해석
- `performance-evaluation` — 성능 벤치마크, 부하 안정성, 체감 성능
- `business-kpi` — 매출/비용 영향, 경영 보고

### QA부서
- `qa-strategy` — 테스트 전략, 케이스 설계, 품질 리스크
- `automation-qa` — UI E2E 자동화, API 자동화, 자동화 안정화
- `defect-triage` — 결함 분류, 재현 보장, 근본 원인 추적
- `release-quality-gate` — 출시 준비 검토, 롤백 점검, 출시 후 모니터링

### 이슈관리부서
- `issue-ops` — 레포별 Linear 매핑, 리뷰·QA 지적 이슈 등록(ezar-linear 규칙, 초안 확인 후) (`/bams:issues`)

## QA 관련 커맨드 구분
- `/bams:qa` — 브라우저 기반 QA 테스트 워크플로우 (자동화 테스트 계획 + 브라우저 검증). `--audit [ui,a11y,perf|all]`이면 탐색 대신 측정형 감사(엔진 `qa-audit`, 관찰 전용)
- `/bams:qc` — QA부서 허브 (qa-strategy 부서장 + 4개 에이전트 선택)
- `/bams:verify` — CI/CD 프리플라이트 (빌드, 린트, 타입체크, 테스트 실행)
- `/bams:issues` — 리뷰·QA에서 확인된 지적을 Linear 이슈로 등록 (review·deep-review·qa 끝에 초안 확인 후 등록. 상태 옮기기·닫기는 `ezar-linear:issues`)

## 시스템 요구사항

- **bams-plugin 에이전트**: 항상 사용 가능 (20개 에이전트)
- **bams-plugin 스킬**: browse, qa-only, qa-audit(`/bams:qa --audit` 내부 엔진), benchmark, cso, ship, land-and-deploy, document-release, retro 등
- 스킬 미설치 시 워크플로우 명령어는 대체 행동으로 동작합니다.

## 병렬화 전략 (v1.1.0)

| 명령어 | 병렬화 포인트 |
|--------|--------------|
| `/bams:init` | Step 6(코드분석) ∥ Step 7(배포점검) 동시 실행 |
| `/bams:dev` | 배치별 테스트 오버랩, 델타 기반 QG 재검증 |
| `/bams:verify` | build ∥ lint ∥ type-check ∥ test 4개 동시 실행 |
| `/bams:review` | 5개 qa-strategy 에이전트 동시 실행 (`--aspect` 지원, `--loop`로 막는 지적이 없을 때까지 수정·재리뷰) |
| `/bams:deep-review` | 5관점 ∥ 구조적리뷰 ∥ Codex 최대 7개 동시 실행 (`--aspect` 지원) |
| `/bams:feature` | Step 5(QA) ∥ Step 6(성능) ∥ Step 7(보안) 동시, 리뷰 캐시, 문서화 조기 시작 |
| `/bams:hotfix` | verify + RQG 오버랩 |
| `/bams:debug` | 기존테스트 ∥ 회귀테스트 생성 동시 |
| `/bams:deploy` | Step 1(RQG) ∥ Step 2(인프라점검) 동시 실행 |
| `/bams:weekly` | 회고 중 백로그 분석 사전 시작 |
| `/bams:security` | 변경 기반 스킵 (git diff 감지) |

## 진행 추적

각 파이프라인의 태스크 상태는 `.crew/board.md`, 파이프라인 히스토리는 `.crew/history.md`에 기록됩니다.
