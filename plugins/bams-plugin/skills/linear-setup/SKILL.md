---
name: linear-setup
version: 2.1.0
disable-model-invocation: true
description: |
  bams 커맨드 내부 엔진 — 직접 쓰지 말고 `/bams:issues setup` 사용.
  이 레포의 Linear 팀·프로젝트 매핑을 확인하고, 없으면 git remote 이름으로 후보를 찾아 `.crew/config.md` `## Linear`에 기록한다.
allowed-tools:
  - Bash
  - Read
  - mcp__plugin_linear_linear__list_teams
  - mcp__plugin_linear_linear__list_projects
  - mcp__plugin_linear_linear__list_issue_statuses
  - mcp__plugin_linear_linear__list_issue_labels
---
<!-- AUTO-GENERATED from SKILL.md.tmpl — do not edit directly -->
<!-- Regenerate: bash scripts/gen-skill-docs.sh -->

# linear-setup — 레포 ↔ Linear 매핑

규약 SSOT: `references/linear-protocol.md` §2·§3. 팀·프로젝트를 찾는 순서는 ezar-linear `issues` §2와 같다. 실행 주체: `issue-ops`(메인이 spawn). 이 스킬은 읽기 전용 Linear 조회만 하고, 쓰는 곳은 `.crew/config.md` 하나다.

## 1. 입력

```
mode: resolve            # 매핑 확인. 없으면 후보 반환(NEEDS_CONTEXT)
mode: apply --choice <n> # 메인이 사용자에게 받은 선택을 기록
mode: apply --team <KEY> [--project <이름|id>] [--team-frontend <KEY>] [--team-mobile <KEY>] [--team-backend <KEY>] [--project-<영역> <이름>] | --disable
```

## 2. 매핑 확인

```bash
_lin() { sed -n '/^## Linear/,/^## /p' .crew/config.md 2>/dev/null | sed -n "s/^- $1: *//p" | head -1; }
[ -f .crew/config.md ] || { echo "NO_CREW"; exit 0; }
echo "enabled=$(_lin enabled) team=$(_lin team) team_frontend=$(_lin team_frontend) team_mobile=$(_lin team_mobile) team_backend=$(_lin team_backend) project=$(_lin project) project_id=$(_lin project_id)"
# crew 워크스페이스 설정(같은 저장소에서 /crew:* 를 쓰는 경우) — 후보 1순위
for _c in .crew/*/config.md; do [ -f "$_c" ] && awk '/^linear:/{f=1;next} f&&/^[^ ]/{f=0} f&&/(team|project|enabled):/{gsub(/"/,"");print FILENAME": "$0}' "$_c"; done 2>/dev/null
# 저장소 영역 감지 (references/multi-perspective-review.md §영역별 리뷰 1)
git ls-files 2>/dev/null | awk '/(^|\/)(src\/app\/api|app\/api|pages\/api|server|api|prisma|migrations)\/|\.server\.ts$|\.(sql|py|go|java)$/{b++;next} /(^|\/)(ios|android)\/|\.(swift|dart)$/{m++;next} /\.(tsx|jsx|vue|css|scss)$|(^|\/)(src\/app|app|src\/components|components|pages|public)\//{f++} END{printf "areas: frontend=%d mobile=%d backend=%d\n",f,m,b}'
_REMOTE=$(git remote get-url origin 2>/dev/null); _REPO=$(basename "${_REMOTE:-$(git rev-parse --show-toplevel 2>/dev/null)}" .git)
echo "repo=$(printf '%s' "$_REPO" | tr '[:upper:]' '[:lower:]' | sed -E 's/[^a-z0-9]+/-/g; s/^-//; s/-$//')"
```

- 저장소 CLAUDE.md·AGENTS.md에 Linear 절(팀·프로젝트)이 있으면 그것이 먼저다. `.crew/config.md` 매핑과 다르면 그 차이를 보고하고 CLAUDE.md·AGENTS.md 쪽을 기록 후보 1순위로 둔다.
  `grep -n -i -A6 '^#.*linear' CLAUDE.md AGENTS.md 2>/dev/null | head -20`
- `NO_CREW` → `status: BLOCKED`, "`/bams:init` 먼저". 매핑을 만들지 않는다.
- `enabled=false` → `status: DONE`, `linear: disabled`. 끝.
- `team`이 있으면 검증만 한다: `team`·`team_<영역>` 키마다 `list_teams`에 있고 보관 팀이 아닌지(`displayName`에 `Archive` 없음, 부모가 `JIRA`·`CONF` 아님 — protocol §3), `ENG` 같은 상위 묶음 팀이 아닌지, `project`가 있으면 `list_projects(query: <project>)`로 존재·미보관인지. 영역이 둘 이상 감지됐는데 `team_<영역>`이 하나도 없으면 통과시키되 `DONE_WITH_CONCERNS` + "영역 팀 미설정 — `/bams:issues setup`으로 WEB·MOB·BE 등을 지정할 수 있음"을 붙인다. 통과 → `status: DONE`, 매핑 그대로 반환. 실패 → 아래 3으로(기존 값은 후보 1순위로 표시).

## 3. 후보 찾기 (섹션 없음 또는 검증 실패)

1. `list_teams` 전체(페이지 이어 읽기) → 보관 팀과 그 하위 팀(`displayName`에 `Archive`, 또는 `parentId`가 보관 팀), 상위 묶음 팀(`ENG`처럼 다른 팀의 부모인 팀)은 버린다. **이름만 보면 안 된다** — `Confluence · devops`·`Jira · Push Management` 같은 보관 하위 팀은 이름에 Archive가 없다.
2. `list_projects(query: <repo 토큰 중 가장 긴 것>)`와 `list_projects(orderBy: updatedAt)` 최대 4페이지 → 보관·휴지통·completed·canceled 프로젝트는 버린다.
3. 점수(§3): 이름 정규화값 = repo 100 · 포함 관계 70 · 토큰 겹침 ≥ 0.5 이면 50 · 팀 key/이름이 repo 토큰과 겹치는 팀 40. 프로젝트가 여러 팀이면 (팀, 프로젝트) 쌍으로 나눈다.
4. 점수 순 상위 3개 + `팀만 지정` + `Linear 연동 끄기`를 반환한다. crew 설정 값이 있으면 1번으로 둔다.
5. 영역이 둘 이상 감지되면 영역 팀 제안을 함께 반환한다(protocol §3 후보 찾기 4): frontend → `WEB`, mobile → `MOB`, backend → `BE`, 그리고 "영역 팀 쓰지 않음(기본 팀으로)".

```
status: NEEDS_CONTEXT
needs: "이 레포(<repo>)의 QA 이슈를 어느 Linear 프로젝트에 등록할까요?"
options:
  1. BE / push-server-refactor (점수 100)
  2. BE / push-server (점수 70)
  3. PIPE / (프로젝트 없음) (점수 40)
  4. 팀만 지정 — 팀 key 입력
  5. Linear 연동 끄기
needs_area: "영역별로 다른 팀에 올릴까요? (감지: frontend 120 · backend 48)"
options_area:
  1. frontend → WEB · backend → BE (권장)
  2. 영역 팀 쓰지 않음 — 모두 기본 팀
```

후보가 0개면 options는 4·5만 둔다. 서브에이전트는 직접 묻지 않는다 — 메인이 AskUserQuestion 1회로 묻고 `mode: apply`로 다시 spawn한다.

## 4. 기록 (`mode: apply`)

선택값을 다시 검증(팀 존재·archive 아님·프로젝트 존재)한 뒤 섹션을 쓴다. 기존 `## Linear` 섹션이 있으면 그 섹션만 바꾼다.

```bash
_SEC=$(printf '## Linear\n- enabled: %s\n- team: %s\n- team_frontend: %s\n- team_mobile: %s\n- team_backend: %s\n- project: %s\n- project_frontend: %s\n- project_mobile: %s\n- project_backend: %s\n- project_id: %s\n- repo: %s\n- updated: %s\n' \
  "$ENABLED" "$TEAM" "${TEAM_FE:-(none)}" "${TEAM_MOB:-(none)}" "${TEAM_BE:-(none)}" "${PROJECT:-(none)}" "${PROJECT_FE:-(none)}" "${PROJECT_MOB:-(none)}" "${PROJECT_BE:-(none)}" "${PROJECT_ID:-(none)}" "$REPO" "$(date +%F)")
_TMP=$(mktemp)
SEC="$_SEC" awk '
  /^## Linear[[:space:]]*$/ { print ENVIRON["SEC"]; print ""; skip=1; done=1; next }
  skip && /^## / { skip=0 }
  !skip { print }
  END { if (!done) { print ""; print ENVIRON["SEC"] } }' .crew/config.md > "$_TMP" && mv "$_TMP" .crew/config.md
grep -A12 '^## Linear' .crew/config.md
```

`--disable`이면 `ENABLED=false`, `TEAM=(none)`으로 쓴다. 마지막으로 기록한 팀마다 `list_issue_statuses(team)`·`list_issue_labels(team)`을 읽고, 워크스페이스 라벨 묶음 `저장소`에 레포 이름 라벨이 있는지(`list_issue_labels(name: <repo>)`) 함께 보고한다(없으면 "저장소 라벨 없음 — Linear 설정에서 사람이 추가"). 그리고 종류 라벨(`Bug`·`Feature`·`Improvement`·`Maintenance`·`Research`·`Ops`)과 backlog 상태가 있는지 보고한다(없으면 `DONE_WITH_CONCERNS` + 빠진 항목). 라벨·프로젝트를 만들지 않는다(ezar-linear 훅 G1·G2).

## 5. 반환

`references/linear-protocol.md` §8 형식. `linear: mapped <TEAM>/<PROJECT> [frontend→<KEY> · backend→<KEY>]` 또는 `linear: disabled` 한 줄을 포함한다.
