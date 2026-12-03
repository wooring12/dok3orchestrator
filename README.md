<div align="center">

# dok3orchestrator

**여러 AI 코딩 에이전트(`agy`, `codex`, `claude`, `pi`, `hermes`)를 하나로 묶어 병렬 위임·검증·복구를 자동화하는 무의존성 Go 오케스트레이터**

[![Go Version](https://img.shields.io/badge/Go-1.22%2B-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![Zero Dependencies](https://img.shields.io/badge/Deps-Stdlib%20Only%20(Zero%203rd--Party)-0969da?logo=go&logoColor=white)](#tech-stack)
[![Protocols](https://img.shields.io/badge/Protocols-MCP%20%7C%20A2A%20%7C%20ACP-6741d9?logo=json&logoColor=white)](#architecture)
[![Platforms](https://img.shields.io/badge/Platform-macOS%20%7C%20Linux-2f363d?logo=linux&logoColor=white)](#download--installation)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](./LICENSE)

<br/>

<p>
  <a href="#quick-start">
    <img src="https://img.shields.io/badge/Quick%20Start-CLI%20%26%20MCP-1f6feb?style=for-the-badge&logo=rocket&logoColor=white" alt="Quick Start"/>
  </a>
  <a href="#architecture">
    <img src="https://img.shields.io/badge/Architecture-Diagram-8957e5?style=for-the-badge&logo=diagramsdotnet&logoColor=white" alt="Architecture"/>
  </a>
  <a href="#mcp-tools--a2a-http-api">
    <img src="https://img.shields.io/badge/MCP%20%26%20A2A-17%20Tools-238636?style=for-the-badge&logo=json&logoColor=white" alt="MCP & A2A API"/>
  </a>
</p>

[Demo](#demo) · [Tech Stack](#tech-stack) · [Architecture](#architecture) · [Key Features](#key-features) · [Installation](#download--installation) · [Quick Start](#quick-start) · [MCP & A2A API](#mcp-tools--a2a-http-api) · [Project Structure](#project-structure) · [References](#references--inspirations)

</div>

---

## Demo

<div align="center">
  <img src="./docs/demo.gif" alt="dok3orchestrator Multi-Agent Control Demo" width="100%"/>
</div>

`dok3orchestrator`는 **외부 라이브러리 의존성이 전혀 없는 순수 Go 1.22+ 단일 실행파일**로, 서로 다른 AI 코딩 에이전트들이 한 팀처럼 협업할 수 있게 연결합니다. 내장 실행기(`agy`, `codex`, `claude`)와 설정 파일로 추가하는 에이전트(`pi`, `hermes`, 사용자 CLI)를 하나의 인터페이스로 통합하며, **단일 지휘권 관리 · Git worktree 병렬 격리 · 자동 완료 검증 · 한도 초과 시 대체 에이전트 인계 · 중단 작업 복구**까지 일관된 흐름으로 처리합니다.

---

## Tech Stack

<div align="center">

![Go 1.22+](https://img.shields.io/badge/Go%201.22%2B%20(Stdlib)-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![JSON-RPC 2.0](https://img.shields.io/badge/JSON--RPC%202.0%20%2F%20NDJSON-000000?style=for-the-badge&logo=json&logoColor=white)
![Git Worktree](https://img.shields.io/badge/Git%20Worktrees%20%26%20Checkpoints-F05032?style=for-the-badge&logo=git&logoColor=white)
![macOS](https://img.shields.io/badge/macOS%20(launchd)-000000?style=for-the-badge&logo=apple&logoColor=white)
![Linux](https://img.shields.io/badge/Linux%20(flock)-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Shell%20%2F%20Scripts-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![YAML](https://img.shields.io/badge/YAML%20(AGENTS.yaml)-CB171E?style=for-the-badge&logo=yaml&logoColor=white)
![Apache 2.0](https://img.shields.io/badge/Apache--2.0-D22128?style=for-the-badge&logo=apache&logoColor=white)

</div>

---

## Architecture

<div align="center">
  <img src="./docs/architecture.svg" alt="dok3orchestrator Excalidraw-style Architecture Map" width="100%"/>
</div>

- **명확한 단방향 구조**: `cmd/dok3orchestrator` → `cli` → `mcp · a2a` → `dispatch` → `acp · codex · claude · pi · board · agents · turnwatch · monitor` 순서로만 의존해 유지보수와 테스트가 간단합니다.
- **충돌 없는 파일 잠금 저장소**: 공유 보드(`a2a_board.json`)와 지휘권 리스(`coord.json`)는 파일 단위 `flock`과 임시 파일 원자 교체(`0600`)로 저장되어 여러 에이전트가 동시에 접근해도 데이터가 깨지지 않습니다.
- **다국어 문서 & 명세**: 원작자 [LeeYudok](https://github.com/LeeYudok)의 [NOTICE](./NOTICE)를 포함하며, 다국어 문서는 [README.ko.md](./README.ko.md) · [README.zh.md](./README.zh.md) · [README.ja.md](./README.ja.md), 에이전트 협업 규칙은 [AGENTS.md](./AGENTS.md) · [AGENTS.yaml](./AGENTS.yaml)에서 확인할 수 있습니다.

---

## Key Features

### 1. 멀티 에이전트 협업의 문제를 해결하는 방식

| 기존 방식의 어려움 | `dok3orchestrator`의 해결 방식 |
| :--- | :--- |
| 에이전트마다 실행 옵션, 출력 형식, 세션 재개 방법이 다름 | `acp`, `codex`, `claude`, `pi`, `command` 실행기를 단일 `Dispatcher`와 이름 있는 세션(`-s`)으로 통합 |
| 여러 에이전트가 같은 저장소를 동시에 수정해 파일이 충돌함 | `coord.json` 기반 단일 지휘권 리스(`claim`/`renew`/`handoff`)와 작업별 독립 `git worktree` 격리 제공 |
| 작업 도중 프로세스가 종료되거나 API 한도(429)에 걸려 진행분이 유실됨 | 완료 계약(`DOK3_DONE`), 셸 테스트 검증(`-verify`), 교차 리뷰(`judge=auto`), 30분 쿨다운 후 대체 에이전트 인계(`fallback`), 자동 복구(`recover`) 지원 |
| 에이전트를 호출할 때마다 새로 띄워 초기 대기 시간이 길고 취소가 어려움 | 메모리 상주 ACP 워커 풀(`SessionPool`)로 즉시 응답하고 실행 중에도 턴 취소(`session/cancel`) 및 모드·모델 전환 지원 |
| HTTP API를 열었을 때 무단 실행이나 로컬 경로 노출이 우려됨 | 토큰 미설정 시 로컬 루프백(`127.0.0.1`/`::1`)만 허용, Bearer 토큰 권한 분리, 읽기 전용 `/monitor/snapshot` 민감 정보 마스킹 적용 |

### 2. 지원 실행기(Executor) 한눈에 보기

| `executor.type` | 대상 에이전트 | 실행 방식 | 멀티턴 · 세션 유지 | 읽기 전용 모드 | 중단 시 복구 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `acp` | `agy`, `hermes` | ACP stdio NDJSON 상주 풀 | `SessionPool` + `session/resume` / `session/load` | `mode: "plan"` | 종료된 워커 자동 1회 재기동 |
| `pi` | `pi` | `pi -p --mode json` | 고정 세션 ID (`a2a-pi-*`) 사전 할당 | `read-only` (`--tools read,grep,find,ls`) | 동일 `session_id`로 자동 재개 |
| `codex` | `codex` | `codex exec --json` (JSONL) | `exec resume <thread_id>` | `sandbox: "read-only"` | 동일 `session_name` / `thread_id` 재호출 |
| `claude` | `claude` | `claude -p --output-format json` | `--resume <session_id>` (비용 `cost_usd` 포함) | `permission_mode: "plan"` | 동일 `session_name` / `session_id` 재호출 |
| `command` | 사용자 정의 CLI | `agents.json` 기반 단발 실행 | 단발 실행 (`until_done` 기본 `false`) | CLI 자체 옵션 따름 | 재호출 또는 `fallback` 인계 |

### 3. 안정적인 작업 루프 & Git 워크플로우

- **자동 완료 검증 & 교차 리뷰**: 쓰기 작업은 기본적으로 `DOK3_DONE` 완료 신호를 확인하며, `-verify` 명령이 없으면 다른 에이전트가 읽기 전용으로 결과를 검증(`VERDICT: DONE` + `EVIDENCE:` 근거 필수)합니다.
- **정산 기록 · 대체 인계 · 자동 복구**: 재시도 한도에 도달하거나 할당량 오류가 발생하면 `.dok3-settlement-<task-id>-<agent-id>.md`에 진행 내용을 남긴 뒤 다른 에이전트(`fallback`)에게 같은 작업 폴더로 넘깁니다. 상주 서버(`serve-a2a`)나 `A2A_RECOVER_JOBS=1` MCP 서버는 멈춘 작업을 주기적으로 복구합니다.
- **병렬 그룹 위임 & 안전한 워크트리 정리**: `ask-group`으로 2~16개 워커를 독립 워크트리에서 동시 실행하고, `checkpoint`/`restore`(`refs/dok3/checkpoints/`)로 작업 상태를 저장·복원합니다. 머지가 끝나면 `cleanup-worktree --merged`로 안전한 워크트리만 깔끔하게 정리합니다.

---

## Download & Installation

**Go 1.22+**만 있으면 외부 패키지 다운로드 없이 단일 바이너리를 바로 빌드할 수 있습니다. (YAML 검증 스크립트 실행 시 `python3` + `PyYAML` 선택)

```bash
# 1. 저장소 클론 및 단일 바이너리 빌드
git clone https://github.com/wooring12/dok3orchestrator.git
cd dok3orchestrator
go build -o ~/.local/bin/dok3orchestrator ./cmd/dok3orchestrator

# 2. 코드 포맷 · 정적 분석 · 동시성 테스트 확인
gofmt -l .
go vet ./...
go test -race ./...
```

### MCP 서버 등록 (AGY · Codex · Claude Code)

호출한 에이전트를 구분할 수 있도록 `A2A_AGENT_ID` 환경변수를 함께 지정해 등록합니다.

```bash
agy mcp add --env A2A_AGENT_ID=agy dok3orchestrator -- ~/.local/bin/dok3orchestrator mcp
codex mcp add --env A2A_AGENT_ID=codex dok3orchestrator -- ~/.local/bin/dok3orchestrator mcp
claude mcp add dok3orchestrator -e A2A_AGENT_ID=claude -- ~/.local/bin/dok3orchestrator mcp
```

### macOS 백그라운드 A2A 서버 (`launchd`)

백그라운드 자동 복구(`recover`)를 상시 실행하려면 제공된 스크립트를 사용합니다.

```bash
./scripts/launchd-serve-a2a.sh install   # 자동 시작 등록 및 인증 토큰 생성
./scripts/launchd-serve-a2a.sh status    # 동작 상태 및 /healthz 확인
./scripts/launchd-serve-a2a.sh uninstall # 등록 해제
```

---

## Quick Start

### 1. 에이전트 조회 · 지휘권 확보 · 병렬 위임

```bash
# 사용 가능한 에이전트 카드, 활성 세션, 최근 작업, 지휘권 상태 확인
dok3orchestrator cards

# 지휘권 리스 조회 및 선점 (CAS: expected_term=0)
dok3orchestrator coord status
dok3orchestrator coord claim -agent codex -expected-term 0

# 이름 있는 세션(-s)으로 멀티턴 작업 위임
dok3orchestrator ask-agent -agent pi -s feat-auth -sandbox workspace-write -from codex "인증 미들웨어 단위 테스트 추가"
dok3orchestrator ask-agent -agent pi -s feat-auth -sandbox workspace-write -from codex "추가한 테스트 실행 및 통과 확인"

# 여러 에이전트를 독립 워크트리에서 병렬 실행
dok3orchestrator ask-group -agents codex,claude -worktree HEAD "에러 처리 누락 및 동시성 이슈 검토"
dok3orchestrator group <group-id>
```

### 2. 에이전트 직접 위임 · 세션 제어 · 메시지 보드

```bash
# AGY / Codex / Claude 직접 위임 (-s 세션명, -no-wait 비동기, -verify 자동 검증)
dok3orchestrator ask-agy -s backend -mode auto -verify "go test ./..." "핸들러 입력 검증 보강"
dok3orchestrator ask-codex -s review -sandbox read-only "최근 변경분 동시성 이슈 리뷰"
dok3orchestrator ask-claude -s review -permission-mode plan "internal/board 락 순서 점검"

# 실행 중인 ACP 세션 제어 및 에이전트 간 메시지 송수신
dok3orchestrator sessions
dok3orchestrator set-mode -s backend -mode plan
dok3orchestrator cancel -s backend
dok3orchestrator send -from agy -to codex -intent sync "검증 완료 및 머지 준비"
dok3orchestrator inbox codex
dok3orchestrator watch -all
```

### 3. 체크포인트 · 워크트리 정리 · A2A HTTP 서버

```bash
# 작업 스냅샷 저장 / 복원 / 머지 완료된 워크트리 정리
dok3orchestrator checkpoint <task-id>
dok3orchestrator restore <task-id> <checkpoint-commit-sha>
dok3orchestrator cleanup-worktree --merged

# A2A HTTP 서버 실행 (기본 127.0.0.1:8765) 및 수동 복구
dok3orchestrator serve-a2a -addr 127.0.0.1:8765 -recover-interval 30s
dok3orchestrator recover
```

---

## MCP Tools & A2A HTTP API

### MCP 제공 도구 (17개)

| 분류 | MCP 도구 | 역할 |
| :--- | :--- | :--- |
| **에이전트 · 풀 · 역할** | `a2a_discover_agents`, `a2a_pool`, `a2a_agent_role` | 에이전트 카드·경고 조회, 동시 실행 한도(`min`/`max`/`max_total`) 관리, 역할 라벨 설정 |
| **지휘권 리스** | `a2a_coordinator_lease` | `coord.json` 기반 단일 지휘권 `status` / `claim` / `renew` / `handoff` (`expected_term` CAS) |
| **에이전트 위임** | `a2a_delegate_to_agent`, `acp_delegate_to_agy`, `a2a_delegate_to_codex`, `a2a_delegate_to_claude` | 개별 에이전트 동기/비동기 위임 및 `verify`/`until_done`/`fallback`/`judge` 제어 |
| **그룹 · 체크포인트** | `a2a_delegate_group`, `a2a_group_status`, `a2a_task_checkpoint`, `a2a_restore_checkpoint`, `a2a_cleanup_worktree` | 다중 워커 격리 워크트리 병렬 위임, 체크포인트 스냅샷/복원, 머지 검증 후 정리 |
| **세션 · 메시지 보드** | `acp_session_control`, `a2a_send_message`, `a2a_receive_messages`, `a2a_task_status` | 상주 ACP 세션 제어(`cancel`/`set_mode`/`set_model`/`close`), 보드 메시지·태스크 상태 조회 |

### A2A HTTP 엔드포인트 (`serve-a2a`)

| 엔드포인트 | 메서드 | 설명 |
| :--- | :---: | :--- |
| `GET /.well-known/agent.json` · `GET /agents` | `GET` | 등록된 에이전트 카드, 명명 세션, 최근 태스크, 풀 상태 반환 |
| `GET /monitor/snapshot` | `GET` | 프롬프트 본문·`cwd`·세션 ID를 마스킹한 모니터링용 스냅샷 (`1s` 캐시) |
| `GET /healthz` | `GET` | 인증 없이 확인 가능한 경량 헬스 체크 |
| `POST /a2a` | `POST` | JSON-RPC 2.0 (`acp/agy`, `acp/control`, `a2a/codex`, `a2a/claude`, `a2a/pool`, `a2a/role`, `tasks/send`, `tasks/get`) |

<details>
<summary>주요 환경변수 및 데이터 파일 경로</summary>

| 환경변수 | 기본값 | 용도 |
| :--- | :--- | :--- |
| `A2A_AGENT_ID` | (없음) | 호출자 에이전트 ID (`from_agent` / `-from` 미지정 시 발신자 고정) |
| `A2A_BRIDGE_STORE` | `~/.local/share/dok3orchestrator/a2a_board.json` | 태스크·메시지·명명 세션 저장소 (`coord.json` 동일 경로) |
| `A2A_AGENTS_FILE` | `~/.local/share/dok3orchestrator/agents.json` | 동적 에이전트(`pi`, `hermes`, 사용자 CLI) 등록 파일 |
| `A2A_POOL_FILE` | `~/.local/share/dok3orchestrator/pool.json` | 계열별 동시성 하한/상한 및 `stale_after_seconds` 설정 |
| `A2A_JOBS_FILE` | `~/.local/share/dok3orchestrator/jobs.json` | `default_fallback`, `max_attempts`, `judge`, `stall_timeout`, `session_idle_ttl` 기본값 |
| `A2A_SERVER_TOKEN` / `_FILE` | (없음) | 설정 시 모든 HTTP API에 Bearer 토큰 인증 요구 |
| `A2A_PRIVILEGED_WRITE_TOKEN` | (없음) | HTTP 환경에서 `worktree_base` 위임·역할 변경·`danger-full-access` 허용 |
| `A2A_POOL_WRITE_TOKEN` | (없음) | HTTP 환경에서 `a2a/pool` `set` 변경 허용 |
| `A2A_RECOVER_JOBS` | (없음) | `1` 설정 시 `mcp` 서버 실행 중 중단된 작업 자동 복구 활성화 |

</details>

---

## Project Structure

```text
dok3orchestrator/
├── cmd/dok3orchestrator/       # CLI 진입점 (cli.Run 호출)
├── docs/                       # 데모 GIF · 아키텍처 다이어그램 SVG
├── internal/
│   ├── a2a/                    # A2A HTTP 서버 (/.well-known/agent.json, /a2a, /monitor/snapshot, 인증)
│   ├── acp/                    # ACP 프로토콜, 상주 SessionPool, 비선점 취소, 테스트 모의 에이전트
│   ├── agents/                 # 내장 에이전트 카드(agy/codex/claude) + agents.json 동적 레지스트리
│   ├── board/                  # 공유 보드(태스크·메시지·세션·그룹) · coord.json 리스 · pool · file flock
│   ├── claude/                 # claude -p --output-format json 실행기
│   ├── cli/                    # 서브커맨드 · watch · coord · pool · role · 워크플로우 명령
│   ├── codex/                  # codex exec/resume JSONL 실행기
│   ├── datadir/                # 데이터 디렉터리 경로 해석
│   ├── dispatch/               # MCP/HTTP 도구 스키마, 라우팅, 작업 루프(verify/judge/fallback/recover), worktree
│   ├── gate/                   # 작업 디렉터리 개인 게이트 감지
│   ├── jsonrpc/                # MCP · A2A 공용 JSON-RPC 2.0 타입
│   ├── mcp/                    # MCP stdio JSON-RPC 서버
│   ├── monitor/                # 민감 정보를 제외한 읽기 전용 모니터링 스냅샷 생성기
│   ├── pi/                     # pi -p --mode json 결정적 session_id 멀티턴 실행기
│   └── turnwatch/              # 무응답(stall_timeout) 감시 및 JSONL 스트림 관찰기
├── scripts/
│   ├── check-agents-yaml.sh    # AGENTS.yaml 스키마 · 경로 정합성 검증
│   ├── commit-msg.sh           # 커밋 메시지 규칙 검사 훅
│   └── launchd-serve-a2a.sh    # macOS launchd 상주 A2A 서버 관리 스크립트
├── .github/workflows/go.yml    # CI (gofmt, go vet, go test -race, AGENTS.yaml 검증)
├── AGENTS.md / AGENTS.yaml     # 멀티 에이전트 협업 규칙 및 컴포넌트 명세
├── NOTICE                      # 원작자(LeeYudok) 저작권 고지
└── LICENSE                     # Apache License 2.0
```

---

## References & Inspirations

`dok3orchestrator`의 프로토콜 브리지와 세션 런타임은 아래 표준과 오픈소스 프로젝트의 설계를 참고했습니다.

| 분류 | 레퍼런스 | 반영된 핵심 설계 패턴 |
| :--- | :--- | :--- |
| **ACP Session Runtime** | [openclaw/acpx](https://github.com/openclaw/acpx) | 명명 세션(`-s`), 상주 워커 풀, `turnMu`/`writeMu` 분리 기반 비선점 턴 제어 |
| **Agent Client Protocol** | [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) | `initialize`, `session/new`, `session/resume`, `session/load`, `session/prompt`, `session/cancel` NDJSON 연동 |
| **Model Context Protocol** | [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) | `dok3orchestrator mcp` stdio 서버 및 17개 오케스트레이션 도구 스키마 |
| **Agent2Agent Protocol** | [Agent2Agent (A2A) Protocol](https://google.github.io/A2A/) | `/.well-known/agent.json` Agent Card 디스커버리 및 JSON-RPC 2.0 태스크 위임 |
| **RPC & Isolation** | [JSON-RPC 2.0 Spec](https://www.jsonrpc.org/specification) · [Git Worktree Docs](https://git-scm.com/docs/git-worktree) | MCP/HTTP 공용 JSON-RPC 프레이밍, 커밋 기반 병렬 워크트리 격리 및 체크포인트 |
| **Zero-Dep Go Runtime** | [Go 1.22 Standard Library](https://pkg.go.dev/std) | 서드파티 패키지 없는 `net/http` 라우팅, 원자 파일 저장, `syscall.Flock` |

---

## License

Distributed under the Apache License 2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for details.
