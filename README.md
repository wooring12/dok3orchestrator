<div align="center">

# dok3orchestrator

**멀티 AI 코딩 에이전트(`agy`, `codex`, `claude`, `pi`, `hermes`)를 MCP · A2A HTTP · CLI로 연결해 상호 위임·지휘권 리스·작업 루프를 조율하는 Go 단일 바이너리 오케스트레이터**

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
  <img src="./docs/demo.gif" alt="dok3orchestrator CLI & Orchestration Demo" width="100%"/>
</div>

`dok3orchestrator`는 **외부 의존성 없는(`go.mod` 서드파티 패키지 0개) 순수 Go 1.22+ 단일 실행파일**로, 내장 실행기(`agy` ACP 상주 풀, `codex`, `claude`)와 `agents.json` 동적 실행기(`pi`, `hermes`, 일반 `command`)를 하나의 `Dispatcher`로 통합합니다. 단일 바이너리 복사만으로 로컬 환경, SSH 원격 호스트, 폐쇄망 Linux 환경에서 즉시 동작하며, 공유 파일 보드(`a2a_board.json`)·CAS 기반 지휘권 리스(`coord.json`)·격리 Git worktree·완료 검증/대체 위임(`fallback`)/재시작 복구(`recover`)까지 일관된 작업 루프로 처리합니다.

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

- **단방향 패키지 의존 구조**: `cmd/dok3orchestrator` → `cli` → `mcp · a2a` → `dispatch` → `acp · codex · claude · pi · board · agents · turnwatch · monitor` 방향으로만 의존하며 하위 패키지는 상위 패키지를 import 하지 않습니다.
- **무경합 파일 잠금 & 원자 교체**: 보드(`a2a_board.json`)와 지휘권 리스(`coord.json`)를 별도 `flock` 파일(`*.lock`)과 `os.CreateTemp` + `os.Rename`(`0600`)으로 분리해 여러 에이전트 프로세스가 동시에 접근해도 교착이나 데이터 손상이 발생하지 않습니다.
- **원작자 & 문서 체계**: 원작자 [LeeYudok](https://github.com/LeeYudok)의 [NOTICE](./NOTICE)를 보존하며, 영문/다국어 문서는 [README.ko.md](./README.ko.md) · [README.zh.md](./README.zh.md) · [README.ja.md](./README.ja.md), 에이전트 협업 명세는 [AGENTS.md](./AGENTS.md) · [AGENTS.yaml](./AGENTS.yaml)에서 관리합니다.

---

## Key Features

### 1. 멀티 에이전트 환경의 문제와 해결 방식

| 기존 멀티 에이전트 협업의 문제 | `dok3orchestrator`의 해결 방식 |
| :--- | :--- |
| 에이전트마다 CLI 플래그·스트리밍 포맷·세션 ID 관리 방식이 제각각임 | `acp`, `codex`, `claude`, `pi`, `command` 실행기를 단일 `Dispatcher`와 명명 세션(`-s`)으로 추상화 |
| 여러 에이전트가 동시에 코드를 수정하며 지휘권이 충돌하거나 덮어씀 | `coord.json` + `expected_term` CAS 기반 단일 지휘권 리스(`claim`/`renew`/`handoff`) 및 에이전트별 `git worktree` 격리 |
| 위임 중 프로세스가 죽거나 사용량 한도(429/Quota)에 걸리면 작업이 유실됨 | `DOK3_DONE` 완료 계약 + `-verify` 셸 검증 + `judge=auto`(`EVIDENCE:` 필수) + 30분 쿨다운 `fallback` + `serve-a2a`/`recover` 자동 재개 |
| `agy acp` 같은 에이전트를 매번 띄우면 초기화 지연이 크고 턴 취소가 어려움 | 메모리 상주 `SessionPool` + `turnMu`/`writeMu` 분리로 비선점 `session/cancel`, 런타임 `mode`/`model` 전환, `session/request_permission` 자동 승인 |
| HTTP API 개방 시 인증 없이 로컬 실행 권한이나 작업 디렉터리가 노출될 수 있음 | 토큰 미설정 시 루프백(`127.0.0.1`/`::1`) 전용 강제, `ReadHeaderTimeout: 5s` · `1 MiB` 본문 상한, Bearer 토큰 기반 특권 작업 분리, 읽기 전용 `/monitor/snapshot` 마스킹 |

### 2. 실행기(Executor) 비교

| `executor.type` | 대상 에이전트 | 프로토콜 / 실행 방식 | 멀티턴 · 세션 재개 | 읽기 전용 샌드박스 | 비정상 종료 복구 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `acp` | `agy`, `hermes` | ACP stdio NDJSON 상주 풀 | `SessionPool` + `session/resume` / `session/load` | `mode: "plan"` | 죽은 워커 자동 1회 재기동 |
| `pi` | `pi` | `pi -p --mode json` | 선할당 결정적 `--session-id` (`a2a-pi-*`) | `read-only` (`--tools read,grep,find,ls`) | 크래시 시 같은 `session_id` 자동 재개 (`recovered: true`) |
| `codex` | `codex` | `codex exec --json` (JSONL) | `exec resume <thread_id>` | `sandbox: "read-only"` | 동일 `session_name` / `thread_id` 재호출 |
| `claude` | `claude` | `claude -p --output-format json` | `--resume <session_id>` (비용 `cost_usd` 반환) | `permission_mode: "plan"` | 동일 `session_name` / `session_id` 재호출 |
| `command` | 사용자 정의 CLI | `agents.json` 기반 1회성 실행 | 단발 실행 (`until_done` 기본 `false`) | CLI 자체 옵션에 따름 | 재호출 또는 `fallback` 인계 |

### 3. 관리형 작업 루프 (Managed Jobs) & Git 워크플로우

- **완료 계약 & 자동 판정**: 쓰기 작업은 기본적으로 `DOK3_DONE` 완료 마커를 요구하며(`until_done`), `-verify` 명령이 없으면 `judge=auto`가 다른 후보 에이전트로 읽기 전용 검증(`VERDICT: DONE` + `EVIDENCE:` 줄 필수)을 수행합니다.
- **정산(Settling) · 대체 인계(Fallback) · 복구(Recover)**: 시도 상한 소진 시 `.dok3-settlement-<task-id>-<agent-id>.md` 정산 노트를 남긴 뒤 `fallback` 에이전트에 같은 `task_id`·`cwd`로 인계합니다. `serve-a2a` 또는 `A2A_RECOVER_JOBS=1` MCP 서버는 고아 `working` 작업을 주기적으로 복구합니다.
- **그룹 위임 · 체크포인트 · 머지 후 정리**: `ask-group`으로 단일 커밋 기준 2–16개 워커를 병렬 격리 실행하고, `checkpoint`/`restore`(`refs/dok3/checkpoints/`)로 작업 트리를 스냅샷·복원하며, PR 머지 후 `cleanup-worktree --merged`로 깨끗한 워크트리만 안전하게 정리합니다.

---

## Download & Installation

사전 요구사항은 **Go 1.22+** (YAML 검사 스크립트 실행 시 `python3` + `PyYAML` 선택)뿐이며, Go 서드파티 모듈 의존성이 전혀 없습니다.

```bash
# 1. 저장소 클론 및 단일 바이너리 빌드
git clone https://github.com/wooring12/dok3orchestrator.git
cd dok3orchestrator
go build -o ~/.local/bin/dok3orchestrator ./cmd/dok3orchestrator

# 2. 단위 테스트 · 정적 분석 · 포맷 검증
gofmt -l .
go vet ./...
go test -race ./...
```

### MCP 서버 등록 (AGY · Codex · Claude Code)

호출자 ID를 고정하려면 `A2A_AGENT_ID` 환경변수를 함께 지정합니다.

```bash
agy mcp add --env A2A_AGENT_ID=agy dok3orchestrator -- ~/.local/bin/dok3orchestrator mcp
codex mcp add --env A2A_AGENT_ID=codex dok3orchestrator -- ~/.local/bin/dok3orchestrator mcp
claude mcp add dok3orchestrator -e A2A_AGENT_ID=claude -- ~/.local/bin/dok3orchestrator mcp
```

### macOS 상주 A2A 서버 (`launchd`)

재시작 자동 복구(`recover`)를 상시 유지하려면 동봉된 `launchd` 스크립트를 사용할 수 있습니다.

```bash
./scripts/launchd-serve-a2a.sh install   # RunAtLoad + KeepAlive + 토큰 자동 생성
./scripts/launchd-serve-a2a.sh status    # 상태 및 /healthz 확인
./scripts/launchd-serve-a2a.sh uninstall # 해제
```

---

## Quick Start

### 1. 에이전트 탐색 · 지휘권 리스 · 단일/그룹 위임

```bash
# 사용 가능한 Agent Card, 명명 세션, 최근 태스크, 지휘권 상태 확인
dok3orchestrator cards

# 지휘권 리스 선점 (CAS: expected_term=0) 및 상태 조회
dok3orchestrator coord status
dok3orchestrator coord claim -agent codex -expected-term 0

# 통합 위임 (Pi 멀티턴 개발 & 읽기 전용 검증)
dok3orchestrator ask-agent -agent pi -s feat-auth -sandbox workspace-write -from codex "인증 미들웨어 단위 테스트 추가"
dok3orchestrator ask-agent -agent pi -s feat-auth -sandbox workspace-write -from codex "추가한 테스트 실행 및 통과 확인"

# 단일 커밋 기반 다중 워커 격리 워크트리 병렬 리뷰
dok3orchestrator ask-group -agents codex,claude -worktree HEAD "에러 래핑 누락 및 경합 조건 검토"
dok3orchestrator group <group-id>
```

### 2. 에이전트별 위임 · 세션 제어 · 보드 수신함

```bash
# AGY / Codex / Claude 직접 위임 (-s 명명 세션, -no-wait 비동기, -verify 자동 검증)
dok3orchestrator ask-agy -s backend -mode auto -verify "go test ./..." "핸들러 입력 검증 보강"
dok3orchestrator ask-codex -s review -sandbox read-only "최근 변경분 동시성 이슈 리뷰"
dok3orchestrator ask-claude -s review -permission-mode plan "internal/board 락 순서 점검"

# 상주 ACP 세션 런타임 제어 및 공유 보드 메시지 송수신
dok3orchestrator sessions
dok3orchestrator set-mode -s backend -mode plan
dok3orchestrator cancel -s backend
dok3orchestrator send -from agy -to codex -intent sync "검증 완료 및 머지 준비"
dok3orchestrator inbox codex
dok3orchestrator watch -all
```

### 3. 체크포인트 · 워크트리 정리 · A2A HTTP 서버

```bash
# 완료 태스크 파일 체크포인트 생성 / 복원 / 머지 완료 워크트리 일괄 정리
dok3orchestrator checkpoint <task-id>
dok3orchestrator restore <task-id> <checkpoint-commit-sha>
dok3orchestrator cleanup-worktree --merged

# A2A HTTP 서버 기동 (기본 루프백 127.0.0.1:8765) 및 수동 복구
dok3orchestrator serve-a2a -addr 127.0.0.1:8765 -recover-interval 30s
dok3orchestrator recover
```

---

## MCP Tools & A2A HTTP API

### MCP 노출 도구 (17개)

| 분류 | MCP 도구 | 역할 |
| :--- | :--- | :--- |
| **디스커버리 · 풀 · 역할** | `a2a_discover_agents`, `a2a_pool`, `a2a_agent_role` | Agent Card/경고 조회, 계열별 동시 실행 한도(`min`/`max`/`max_total`), 역할 라벨 관리 |
| **지휘권 리스** | `a2a_coordinator_lease` | `coord.json` 기반 지휘권 `status` / `claim` / `renew` / `handoff` (`expected_term` CAS) |
| **에이전트 위임** | `a2a_delegate_to_agent`, `acp_delegate_to_agy`, `a2a_delegate_to_codex`, `a2a_delegate_to_claude` | 개별 에이전트 동기/비동기 위임 및 `verify`/`until_done`/`fallback`/`judge` 작업 제어 |
| **그룹 · 체크포인트** | `a2a_delegate_group`, `a2a_group_status`, `a2a_task_checkpoint`, `a2a_restore_checkpoint`, `a2a_cleanup_worktree` | 다중 워커 격리 워크트리 병렬 위임, 체크포인트 스냅샷/복원, `origin/main` 머지 검증 정리 |
| **세션 · 보드 메시지** | `acp_session_control`, `a2a_send_message`, `a2a_receive_messages`, `a2a_task_status` | 상주 ACP 세션 제어(`cancel`/`set_mode`/`set_model`/`close`), 보드 메시지 및 태스크 상태 조회 |

### A2A HTTP 엔드포인트 (`serve-a2a`)

| 엔드포인트 | 메서드 | 설명 |
| :--- | :---: | :--- |
| `GET /.well-known/agent.json` · `GET /agents` | `GET` | Agent Card, 명명 세션, 최근 태스크, 풀 상태 반환 |
| `GET /monitor/snapshot` | `GET` | 프롬프트 본문·`cwd`·세션 ID를 제외한 콘솔용 읽기 전용 스냅샷 (`1s` 캐시) |
| `GET /healthz` | `GET` | 토큰 인증 예외 경량 헬스 체크 |
| `POST /a2a` | `POST` | JSON-RPC 2.0 (`acp/agy`, `acp/control`, `a2a/codex`, `a2a/claude`, `a2a/pool`, `a2a/role`, `tasks/send`, `tasks/get`) |

<details>
<summary>주요 환경변수 및 로컬 데이터 파일 경로</summary>

| 환경변수 | 기본값 | 용도 |
| :--- | :--- | :--- |
| `A2A_AGENT_ID` | (없음) | 호출자 에이전트 ID (`from_agent` / `-from` 미지정 시 발신자 고정) |
| `A2A_BRIDGE_STORE` | `~/.local/share/dok3orchestrator/a2a_board.json` | 태스크·메시지·명명 세션 저장소 (`coord.json`은 동일 디렉터리) |
| `A2A_AGENTS_FILE` | `~/.local/share/dok3orchestrator/agents.json` | 동적 에이전트(`pi`, `hermes`, 커스텀 CLI) 카드 등록 파일 |
| `A2A_POOL_FILE` | `~/.local/share/dok3orchestrator/pool.json` | 계열별 동시성 하한/상한 및 `stale_after_seconds` 설정 |
| `A2A_JOBS_FILE` | `~/.local/share/dok3orchestrator/jobs.json` | `default_fallback`, `max_attempts`, `judge`, `stall_timeout`, `session_idle_ttl` 기본값 |
| `A2A_SERVER_TOKEN` / `_FILE` | (없음) | 설정 시 모든 HTTP 엔드포인트에 Bearer 토큰 인증 필수 |
| `A2A_PRIVILEGED_WRITE_TOKEN` | (없음) | HTTP 환경에서 `worktree_base` 위임·역할 변경·`danger-full-access` 허용 |
| `A2A_POOL_WRITE_TOKEN` | (없음) | HTTP 환경에서 `a2a/pool` `set` 변경 허용 |
| `A2A_RECOVER_JOBS` | (없음) | `1` 설정 시 `mcp` 서버 기동 중 고아 작업 주기 복구 활성화 |

</details>

---

## Project Structure

```text
dok3orchestrator/
├── cmd/dok3orchestrator/       # CLI 진입점 (cli.Run 호출 전용)
├── docs/                       # 터미널 데모 GIF · Excalidraw 스타일 아키텍처 SVG
├── internal/
│   ├── a2a/                    # A2A HTTP 서버 (/.well-known/agent.json, /a2a, /monitor/snapshot, Bearer 인증)
│   ├── acp/                    # ACP 프로토콜, 상주 SessionPool, 비선점 cancel, acptest 모의 에이전트
│   ├── agents/                 # 내장 Agent Card(agy/codex/claude) + agents.json 동적 레지스트리
│   ├── board/                  # 공유 보드(태스크·메시지·세션·그룹) · coord.json CAS 리스 · pool · file flock
│   ├── claude/                 # claude -p --output-format json 러너
│   ├── cli/                    # 서브커맨드/플래그 · watch · coord · pool · role · workflow 명령
│   ├── codex/                  # codex exec/resume JSONL 러너
│   ├── datadir/                # 데이터 디렉터리 경로 해석 및 레거시 경로 마이그레이션
│   ├── dispatch/               # MCP/HTTP 도구 스키마, 라우팅, 작업 루프(verify/judge/fallback/recover), worktree
│   ├── gate/                   # 작업 디렉터리 개인 게이트(.claude/state/personal-gate) 감지
│   ├── jsonrpc/                # MCP · A2A 공용 JSON-RPC 2.0 요청 타입
│   ├── mcp/                    # MCP stdio JSON-RPC 서버
│   ├── monitor/                # 민감 경로/본문을 제외한 읽기 전용 모니터링 스냅샷 생성기
│   ├── pi/                     # pi -p --mode json 결정적 session_id 멀티턴/샌드박스 러너
│   └── turnwatch/              # 턴 무응답(stall_timeout) 감시 및 스트리밍 JSONL 관찰기
├── scripts/
│   ├── check-agents-yaml.sh    # AGENTS.yaml 스키마 · 경로 정합성 검증
│   ├── commit-msg.sh           # 커밋 메시지 규칙 검사 훅
│   └── launchd-serve-a2a.sh    # macOS launchd 상주 A2A 서버 설치/상태/제거
├── .github/workflows/go.yml    # CI (gofmt, go vet, go test -race, AGENTS.yaml 검증)
├── AGENTS.md / AGENTS.yaml     # 멀티 에이전트 협업 규칙 및 기계 판독 컴포넌트 그래프
├── NOTICE                      # 원작자(LeeYudok) 저작권 고지
└── LICENSE                     # Apache License 2.0
```

---

## References & Inspirations

`dok3orchestrator`의 프로토콜 브리지와 세션 런타임은 아래 표준 및 오픈소스 프로젝트의 설계를 바탕으로 구현되었습니다.

| 분류 | 레퍼런스 | 반영된 핵심 설계 패턴 |
| :--- | :--- | :--- |
| **ACP Session Runtime** | [openclaw/acpx](https://github.com/openclaw/acpx) | 명명 세션(`-s`), 상주 워커 풀, `turnMu`/`writeMu` 분리 기반 비선점 턴 제어 구조 |
| **Agent Client Protocol** | [Agent Client Protocol (ACP)](https://agentclientprotocol.com/) | `initialize`, `session/new`, `session/resume`, `session/load`, `session/prompt`, `session/cancel` NDJSON 연동 |
| **Model Context Protocol** | [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) | `dok3orchestrator mcp` stdio 서버 및 17개 오케스트레이션 도구 스키마 노출 |
| **Agent2Agent Protocol** | [Agent2Agent (A2A) Protocol](https://google.github.io/A2A/) | `/.well-known/agent.json` Agent Card 디스커버리 및 JSON-RPC 2.0 태스크 위임 모델 |
| **RPC & Isolation** | [JSON-RPC 2.0 Spec](https://www.jsonrpc.org/specification) · [Git Worktree Docs](https://git-scm.com/docs/git-worktree) | MCP/HTTP 공용 JSON-RPC 프레이밍, 커밋 기반 병렬 워커 워크트리 격리 및 체크포인트 |
| **Zero-Dep Go Runtime** | [Go 1.22 Standard Library](https://pkg.go.dev/std) | 서드파티 패키지 없는 `net/http` 메서드 라우팅, `os.CreateTemp`/`Rename` 원자 저장, `syscall.Flock` |

---

## License

Distributed under the Apache License 2.0. See [LICENSE](./LICENSE) and [NOTICE](./NOTICE) for details.
