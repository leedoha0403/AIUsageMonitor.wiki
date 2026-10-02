# AI Usage Monitor

> Claude Code와 Codex의 사용량과 갱신 시간을 한눈에 확인하는 Windows 데스크톱 모니터

![Main Preview](images/main-preview.png)

5시간·주간 사용량, 다음 갱신 시간, 남은 시간을 실시간으로 보여 줍니다.
작업할 때는 작업표시줄 칩과 미니 위젯만 띄워 두고, 필요하면 위젯을 화면 가장자리로 접어 둘 수 있습니다.

---

## ✨ 주요 기능

| | 기능 |
|---|---|
| 📊 | Claude Code / Codex 5시간·주간 사용량 확인 |
| ⏱️ | 다음 갱신 시간과 남은 시간 표시 |
| 🪟 | 작업표시줄 칩 · 미니 위젯 · 대시보드, 3단계 화면 |
| 📌 | Always On Top · 투명도 조절 |
| ↔️ | 화면 가장자리 자석 도킹 / 폴딩 (Auto-hide Handle) |
| 🔔 | 사용량 임계치 알림 · 갱신 가능 알림 |
| ⏰ | 예약 갱신: 지정한 시각에 새 사용 주기 시작 |
| 👤 | 멀티 계정 동시 모니터링 |
| 📈 | 사용 기록 그래프, 사용 속도, 한도 도달 예측 |
| 🔎 | 값마다 출처와 신뢰도 표시, Collector 진단 |
| 🌐 | 한국어 / English, 다크 / 라이트 테마 |

---

# 🖥️ Main Dashboard

![Main Dashboard](images/dashboard.png)

프로그램을 실행하면 등록한 모든 계정의 상태를 한 화면에서 확인할 수 있습니다.

표시 정보:

- 5시간 사용량과 주간 사용량 (사용한 양 / 남은 양 전환)
- 모델별 사용량 (Claude Opus / Sonnet 주간)
- 다음 갱신 시간과 갱신까지 남은 시간
- 현재 계정과 플랜
- 서비스 상태 (정상 / 로그인 필요 / 수집 실패 / 로컬 전용)
- 값마다 어디서 왔는지 (공식 / 세션 로그 / 로컬 캐시 / 수동)와 신뢰도

### 화면 예시

```text
Claude Code · Personal

5시간        72%
███████░░░

다음 갱신    21:38
남은 시간    02:13:59
```

---

# 🪶 Mini Mode

![Mini Mode](images/mini-mode.png)

작업 중에는 작은 위젯으로 줄여서 사용할 수 있습니다.
위젯 모드(간단히 / 보통 / 자세히)에 따라 보이는 정보의 양이 달라집니다.

작업표시줄 바로 위에는 더 작은 **칩**이 항상 떠 있습니다.

![Taskbar Chips](images/chips.png)

```text
Claude·Personal 72%  2:12   Codex·Main 61%  1:45
```

### 특징

- 작은 화면 크기, 드래그 이동 (위치 기억)
- Always On Top
- 사용량 Progress Bar
- 리셋까지 남은 시간 (모든 위젯 모드에서 표시)
- 투명도 20~100% (우클릭 메뉴 슬라이더), 마우스를 올리면 불투명
- 칩을 클릭하면 위젯이 열리고, 더블클릭하면 대시보드가 열림

---

# 📌 Edge Dock

![Edge Dock](images/edge-dock.png)

위젯을 화면 가장자리 근처로 끌면 **자석처럼 붙습니다.**
붙은 상태에서 헤더의 화살표 버튼을 누르면 위젯이 그 가장자리로 슥 들어갑니다.

접힌 상태에서는 작은 **Auto-hide Handle**만 남고, 처음 나타날 때 깜빡여서 위치를 알려 줍니다.

![Collapsed Handle](images/edge-handle.png)

Handle에 마우스를 올리면 위젯이 다시 나오고, 마우스를 치우면 다시 들어갑니다.

```text
Normal

┌─────────────────┐
│ Claude     72%  │
│ Codex      61%  │
└─────────────────┘

        ↓  ▶ 접기

Collapsed

                  ┌──┐
Screen Edge ──────│‹ │
                  │⋮ │
                  └──┘
```

- 상하좌우 가장자리와 모니터 여러 대 지원
- 도킹·접힘 상태는 재시작 후에도 유지

---

# 📊 Detail View

![Detail View](images/detail-view.png)

대시보드의 개요 카드에서는 계정별 상태를 더 자세히 볼 수 있습니다.

### 표시 항목

| 항목 | 설명 |
|---|---|
| 5시간 / 주간 | 현재 사용량 |
| 모델별 | Opus / Sonnet 주간 사용량 (Claude) |
| 사용 속도 | 최근 30분 변화량, 시간당 소비율 (추정) |
| 한도 예측 | 지금 속도로 5시간 한도에 도달하는 예상 시각 (추정) |
| 다음 갱신 | 다음 갱신 시간과 남은 시간 |
| 플랜 · 출처 | 플랜, 값의 출처와 신뢰도 |
| 상태 | 정상 / 로그인 필요 / 수집 실패 / 로컬 전용 |
| 마지막 성공 갱신 | 마지막으로 값을 받아온 시간 |
| 필드별 출처 | 5시간 사용량, 리셋 시간 등 값마다 따로 기록한 출처 |

---

# ⏱️ Reset Cycle

![Reset Timer](images/reset-timer.png)

각 서비스의 5시간 사용 주기를 추적해서 다음 사용 가능 시간을 표시합니다.

```text
Claude Code · Personal

윈도우 시작     16:38
다음 갱신       21:38
남은 시간       02:13:59
```

기록 탭에서는 1시간 ~ 30일 범위의 사용량 그래프, 현재 윈도우의 **리셋 타임라인**, 최근 7일간 윈도우별 최대 사용량과 한도 도달 횟수를 볼 수 있습니다.

![History](images/history.png)

---

# ⏰ Renewal Reservation

![Reservation](images/reservation.png)

다음 사용 주기를 시작할 시점을 미리 예약할 수 있습니다.
예약한 시각이 되면 CLI에 **최소 요청("hi") 1회**를 보내 새 5시간 주기를 시작합니다.

실행 시간:

- **갱신 가능 즉시**
- **시간 지정** (예: 갱신 가능 18:42지만 20:00에 시작)
- **갱신 가능 후 지연** (예: 갱신 가능 18:42 + 1시간 30분 → 20:12)

반복: 한 번만 / 매 갱신 가능 시 / 지정 시간대만 (예: 09:00~02:00, 새벽 제외)

### 예약 상태

![Reservation List](images/refresh-list.png)

```text
Claude Code · Personal

다음 갱신 가능   21:38
예약 갱신        ⏱ 21:38 예약됨
                 최소 비용 모드 · 한 번만
```

### 안전장치

- 예약 시각이 되어도 사용량을 다시 조회합니다. 현재 주기가 아직 남아 있으면 실행하지 않고 갱신 가능 시각으로 옮깁니다.
- 같은 계정과 같은 예약 시각으로는 한 번만 실행합니다.
- 실패하면 원인을 구분합니다 (CLI 없음 / 로그인 만료 / 프로세스 실행 실패 / 응답 없음 / 네트워크 오류 / 예약 취소). 자동 재시도는 기본 1분 간격, 최대 3회입니다.
- PC가 절전 중이라 예약 시간을 놓치면: PC가 깨어난 즉시 실행(기본) / 다음 갱신까지 대기 / 실행하지 않음 중 하나를 따릅니다.
- 전용 실행기로 **빈 폴더의 임시 세션**에서 실행합니다. 도구, 프로젝트, 웹 접근은 모두 끕니다.

```text
Claude: claude -p --safe-mode --strict-mcp-config --tools "" --no-session-persistence --effort low --model haiku
Codex : codex exec --ephemeral --ignore-user-config --sandbox read-only -C <빈 폴더> -c model_reasoning_effort=low
```

> 예약 갱신은 실제 모델 요청을 1회 보내므로 사용량이 아주 조금 소모됩니다. 직접 예약한 계정에만 동작합니다.
> 서비스 정책이나 CLI 동작 방식이 바뀌면 이 기능의 동작도 영향을 받을 수 있습니다.

---

# 🔔 Notifications

![Notification](images/notification.png)

다음 상황에 Windows 알림을 받을 수 있습니다.

- 5시간 사용량이 임계치를 넘을 때 (기본 70 / 80 / 90 / 95 / 100%, 같은 주기에서는 새로 넘은 단계만 한 번)
- 갱신 가능 시각이 되었을 때, 그리고 N분 전 사전 알림
- 예약 갱신의 성공 / 실패
- 로그인이 필요할 때 (알림을 클릭하면 로그인 버튼이 있는 위젯이 열림)

```text
Claude Code: 지금 갱신 가능

새 사용 주기를 시작할 수 있습니다.
```

---

# ⚙️ Settings

![Settings](images/settings.png)

사용 환경에 맞게 표시 방식과 기능을 바꿀 수 있습니다.

### Display

- 위젯 모드: 간단히 / 보통 / 자세히
- 창 모드: 미니 / 확장
- 사용량 표시: 사용한 양 / 남은 양
- 언어: 한국어 / English
- 테마: 시스템 / 라이트 / 다크
- 미니 위젯 투명도

### Window

- Always On Top
- 작업표시줄 칩
- Edge Dock / 폴딩 (위젯 헤더의 화살표 버튼)
- 마우스를 올리면 불투명
- Windows 시작 시 자동 실행 (로그인 시 트레이와 칩으로 조용히 시작)

### Collection

- 수집 레벨: Safe (로컬만) / Standard (공식 조회) / Deep (세션 로그 · WSL 탐색)
- 갱신 주기
- 기본(주) 계정

### Reservation

- 계정별 예약 갱신 (실행 시간, 반복, 모델, 요청 문구)
- 갱신 가능 알림 / 사전 알림
- 자동 재시도 간격과 최대 횟수
- 예약 시간을 놓친 경우의 처리
- 실행 로그

---

# 👤 Multiple Accounts

![Accounts](images/accounts.png)

서비스마다 여러 계정을 등록하고 동시에 모니터링할 수 있습니다.
추가 계정은 각자의 CLI 설정 폴더(`CLAUDE_CONFIG_DIR` / `CODEX_HOME`)를 가리킵니다.

```text
Claude Code
 ├─ Personal
 └─ Work

Codex
 ├─ Main
 └─ Sub
```

- 왼쪽 목록에서 계정을 고르면 오른쪽에서 바로 편집하고, 변경 사항은 즉시 저장됩니다
- 계정별 모니터링 켜기/끄기
- 계정별 표시 위치 (미니 / 대시보드): 숨겨도 로그인과 수집은 유지
- 기본 계정(★) 지정
- 로그인이 안 된 계정은 [로그인] 버튼으로 `claude auth login` / `codex login`을 바로 실행하고, CLI가 없으면 설치부터 안내

---

# 🚀 Installation

## Release

[Releases](https://github.com/leedoha0403/AIUsageMonitor/releases)에서 최신 `AIUsageMonitor-vX.Y.Z-win-x64.zip`을 내려받아 압축을 풀고 `AIUsageMonitor.exe`를 실행하면 됩니다. `SHA256SUMS.txt`로 무결성을 확인할 수 있습니다. .NET 런타임 설치는 필요 없습니다(self-contained 단일 파일).

앱 안에서도 설정 탭의 "업데이트 확인" 버튼으로 새 버전을 확인하고 바로 업데이트할 수 있습니다(다운로드 후 자동으로 종료·교체·재시작).

소스에서 직접 빌드하려면 아래처럼 합니다.

## Build

.NET 8 SDK (Windows)가 필요합니다.

```bash
git clone https://github.com/leedoha0403/AIUsageMonitor.git
cd AIUsageMonitor
```

`Start Usage Monitor WPF.cmd`를 더블클릭하면 Release로 빌드한 뒤 앱을 띄우고 cmd 창은 닫힙니다.
직접 빌드하려면:

```bash
dotnet build UsageMonitorWpf/UsageMonitorWpf.csproj -c Release
UsageMonitorWpf/bin/Release/net8.0-windows/AIUsageMonitor.exe
```

앱은 트레이 아이콘에서 열고 닫습니다. 종료는 트레이 메뉴의 "종료"로 합니다.

---

# 🔒 Security

AI Usage Monitor는 인증 정보를 직접 보관하지 않고, 각 CLI가 이미 저장해 둔 로그인 상태를 **읽기 전용**으로 재사용합니다.

- **No Backend · No Telemetry · No API Key · Credential Local Only**
- 로그인 정보(`~/.claude/.credentials.json`, `~/.codex/auth.json`)는 로컬에서 읽어 각 서비스의 공식 도메인(`api.anthropic.com`, `chatgpt.com`)으로만 보냅니다. 앱의 상태 파일, 기록, 로그에는 저장하지 않고 토큰 갱신도 하지 않습니다.
- 수집 레벨 **Safe**에서는 로그인 파일을 읽지 않고 네트워크 요청도 하지 않습니다.
- Codex 세션 로그(Deep)는 `rate_limits`가 들어 있는 줄만 파싱합니다.
- 앱 데이터는 `%APPDATA%\UsageMonitorWpf`(state.json, history.jsonl)에만 저장합니다.

---

# 🏗 Architecture

```text
                        AI Usage Monitor
                               │
         ┌─────────────────────┴─────────────────────┐
         │                                           │
        UI                                     MainViewModel
 (Dashboard · Mini Widget ·                          │
  Taskbar Chips · Edge Handle)       ┌───────────────┼──────────────────┐
                                     │               │                  │
                              UsageAggregator   UsageAnalytics    RefreshScheduler
                                     │         (속도·예측·타임라인)       │
                  ┌──────────────────┴─────────┐                 RefreshRunner
                  │                            │                ┌───────┴───────┐
            Claude Provider              Codex Provider      Claude Adapter  Codex Adapter
       Official → RateLimit* → Local   Official → SessionLog → Local
                  │                            │
                  └──────────── 필드별 병합 (출처 · 신뢰도) ──────┘
                                     │
                            StateStore (state.json · history.jsonl)
                                     │
                         Notifications · Tray · Loc · Theme

 * RateLimit: 모델 호출이 필요해 표시만 하고 실행하지 않음
```

---

# 🗺️ Roadmap

- [x] Claude Code 사용량 표시
- [x] Codex 사용량 표시
- [x] 갱신 시간 계산
- [x] Mini Mode / 작업표시줄 칩
- [x] Always On Top · 투명도
- [x] Edge Dock · 폴딩 · Auto-hide Handle
- [x] 임계치 알림 · 갱신 가능 알림
- [x] 예약 갱신
- [x] 멀티 계정
- [x] 사용 기록 · 사용 속도 · 한도 예측
- [x] 한국어 / English, 다크 테마
- [x] Windows 시작 시 자동 실행
- [x] Theme / Layout Editor (색상 피커)
- [x] 업데이트 확인, 다운로드 및 자동 교체·재시작
- [x] Releases 배포 (단일 실행 파일, 해시 검증)
- [x] 중복 실행 방지
- [ ] 작업표시줄 내부 임베딩
- [~] macOS 지원 (크로스플랫폼 코어 프리뷰 진행 중, 네이티브 UI 미착수)
- [ ] 추가 AI CLI 지원 (Gemini, OpenCode 등)

---

# 📷 Screenshot Gallery

| Dashboard | Mini Mode |
|---|---|
| ![](images/dashboard-small.png) | ![](images/mini-small.png) |

| Settings | Edge Dock |
|---|---|
| ![](images/settings-small.png) | ![](images/edge-small.png) |

---

# ❓ FAQ

### 사용량 조회 자체가 AI 토큰을 소비하나요?

아니요. 사용량은 각 서비스의 공식 사용량 조회 엔드포인트로 가져옵니다. 이것은 모델 호출이 아니라 상태 조회라서 사용량을 소모하지 않습니다.
사용량을 소모하는 기능은 **예약 갱신** 하나뿐이며(최소 요청 1회), 직접 예약한 계정에만 동작합니다.

### API Key가 필요한가요?

필요 없습니다. Claude Code와 Codex CLI에 이미 로그인되어 있으면 그 로그인을 읽기 전용으로 재사용합니다.
로그인이 안 되어 있으면 앱의 [로그인] 버튼으로 CLI 로그인을 바로 실행할 수 있습니다.

### Claude가 "로그인 필요"로 나와요.

Claude 데스크톱 앱에만 로그인한 경우입니다. 데스크톱 앱은 로그인 정보를 따로 암호화해 보관해서 이 앱이 읽을 수 없습니다.
Claude Code CLI를 설치하고 `claude auth login`으로 한 번 로그인하면 됩니다.

### 프로그램을 항상 띄워둘 수 있나요?

작업표시줄 칩, Always On Top, 미니 위젯을 사용할 수 있습니다. Windows 시작 시 자동 실행도 켤 수 있습니다.

### 화면 가장자리에 숨길 수 있나요?

위젯을 가장자리로 끌어 붙인 뒤 화살표 버튼을 누르면 작은 Handle만 남기고 접힙니다. Handle에 마우스를 올리면 다시 펼쳐집니다.

---

# 📜 Changelog

## v0.9.5

- 버그 수정: 주간 한도가 소진된 계정(예: Codex 주간 100%)의 표시 불일치 수정. "다음 갱신 가능"이 "지금 갱신 가능"으로 나오던 것을 주간 리셋 시각과 남은 시간으로 표시, 중복된 "주간" 막대 정리와 사용량 색 적용, "한도 도달 예측"이 "기록 부족"으로 나오던 것을 "한도 도달 · N 후 리셋"으로 표시
- 버그 수정: 월간 한도(Copilot)의 로컬 추정이 다음 리셋을 7일 뒤로 계산하던 것을 한 달 단위로 수정
- 개선: 대시보드 계정 카드의 "다음 리셋" 박스에 주간 리셋까지 남은 시간을 작은 글씨로 추가

## v0.9.4

- 버그 수정: 미니 위젯이 가끔 사라지는 문제 방지. 떠 있거나 접힌 상태여야 하는 위젯이 보이지 않으면 3초 안에 복구 (항상 위 재설정, 화면 밖 위치 보정, 접힘 핸들 복원)
- 성능: 1초 카운트다운은 시간 의존 속성만 갱신하고 모든 창이 숨겨지면 멈춤, 대시보드가 숨겨지면 차트·히스토리·진단 텍스트 생성을 생략, Codex 세션 로그는 파일 끝부터 읽고 캐시, Claude 갱신 CLI는 낮은 우선순위로 실행하고 실패가 이어지면 재시도 간격을 늘림

## v0.9.3

- 버그 수정: 재부팅 후 Claude 로그인이 풀린 것처럼 보이던 문제 완화. 토큰 갱신을 `claude auth status` 대신 `claude -p . --no-session-persistence`로 실행해 CLI가 실제로 토큰을 갱신하도록 변경 (일부 환경에서 `auth status`는 갱신하지 않음)
- 갱신 실행 시 부모 Claude Code 세션 환경변수(`CLAUDECODE`, `CLAUDE_CODE_ENTRYPOINT`)를 제거하고 입출력을 닫으며, 타임아웃을 30초로 조정

## v0.9.2

- 버그 수정: Claude 사용량 조회가 429(요청 과다)로 거절되면 로그인 만료/오류로 오인하지 않고, `Retry-After`(없으면 5분, 최대 30분)만큼 기다렸다가 재시도하며 안내 문구를 표시
- 위젯 기본 크기를 계정 2개 기준으로 조정하고, 상세 보기를 메인 창과 같은 대시보드 크기(1100x760)로 표시
- 내부: 작업표시줄 칩 창과 대시보드 헤더를 공용 Presentation 계층으로 이동, 위젯 도킹 도착 처리 · 호스트 테마 연동 추가, 미사용 위젯 모드/칩 설정 정리

## v0.9.1

- 버그 수정: 주간(월간) 사용량을 다 썼는데도 5시간 창이 0%면 "100% 남음"으로 표시되던 문제. 이제 "0% 남음"으로 표시하고 진행 막대 · 칩 · 알림 임계값 · 리셋 카운트다운도 주간 기준으로 보여줌
- 미니 위젯(독)과 작업표시줄 칩의 남은 시간이 하루 이상이면 `3d 03:35`(3일 3시간 35분) 형식으로 표시
- 내부: 단일 프로젝트를 Core / Presentation / 앱 셸로 분리, ModuleDock 호환 위젯 어댑터와 위젯 소유권 이양(핸드오프) 추가
- 릴리스 페이지 본문을 저장소의 `release-notes/<태그>.md`로 자동 게시

## v0.9.0

- 앱 안에서 바로 업데이트: 설정 탭의 [다운로드]를 누르면 새 `AIUsageMonitor.exe`를 받아 SHA256SUMS로 검증한 뒤, 앱을 종료하고 exe를 교체해 자동으로 다시 시작함. 교체에 실패하면 이전 exe로 되돌리고, 설치 폴더에 쓰기 권한이 없으면 기존처럼 zip을 받아 직접 설치
- 릴리스 자동화: `v*` 태그를 push하면 GitHub Actions가 exe · zip · SHA256SUMS를 빌드해 GitHub Release를 자동으로 게시
- 참고: 0.8.0 이하 버전은 이번 한 번만 zip을 받아 직접 교체해야 자동 업데이트를 쓸 수 있음

## v0.8.0

- 사용량 기록에 "누적 사용량" 보기 추가: 5시간 세션 경계마다 색칠된 블록으로 나눠서 계정별 누적 사용량이 실제로 어떻게 쌓였는지 보여줌 ("시간 사용량"과 세그먼트 버튼으로 전환, 기본값은 시간 사용량)
- 범례(계정 이름)에 마우스를 올리면 해당 계정 선/블록이 앞으로 나오며 강조되고 나머지는 흐려짐
- 기간 선택에 3일(3D) 추가, 기간을 바꾸면 그래프가 뚝 끊기지 않고 부드럽게 전환
- 버그 수정: Claude 로그인이 실제로는 멀쩡한데도 로컬 시계 기준 액세스 토큰 만료 시각만 보고 주기적으로 "로그인 필요"로 잘못 표시되던 문제 (이제 서버의 실제 401/403 응답으로만 판단)
- 버그 수정: 접힌 미니 위젯의 화면 가장자리 Handle을 클릭한 뒤 Alt+F4를 누르면 완전히 닫혀서 이후 Handle이 다시는 안 뜨던 문제
- 미니 위젯 투명도와 작업표시줄 칩 투명도를 따로 설정할 수 있도록 분리
- 예약 알림·예약 갱신이 켜져 있을 때 버튼이 강조색으로 표시되도록 개선
- 중복 실행 방지, exe 파일 이름을 저장소 이름(AIUsageMonitor)과 통일

## v0.7.0

- 미니 위젯 · 작업표시줄 칩 창이 Alt+F4 등으로 완전히 종료될 수 있던 문제 수정: 대시보드처럼 트레이로 숨김 처리(앱 완전 종료는 트레이 메뉴의 "종료"로만)
- 미니 위젯 우클릭 메뉴에 "칩 보이기"(칩이 숨어 있을 때), 칩 우클릭 메뉴에 "위젯 보이기"(위젯이 숨어 있을 때) 추가
- 로그아웃 상태에서도 마지막으로 알던 리셋 시각으로 카운트다운이 계속 흐르던 문제 수정("-"로 고정 표시)
- 로그아웃 상태에서 예약 갱신 탭의 "예약 설정" 버튼이 여전히 활성화돼 새 예약을 만들 수 있던 문제 수정
- Windows 로그인 시작 시 미니 위젯 위치가 가끔 어긋나던 문제 완화: 2초 후 저장된 위치 재적용
- 버그 수정: 수동 리셋처럼 앱이 직접 실행하지 않은 갱신도 즉시 활성 창으로 인식하도록 수정(기존엔 몇 분간 "갱신 가능"으로 잘못 표시됨)

## v0.6.0

- GitHub Copilot 지원 추가: Copilot CLI 로그인을 읽기 전용으로 재사용해 월간 프리미엄 요청 한도 조회(Copilot은 5시간 창이 없어 월간 한도를 주 지표로 표시, 예약 갱신·5H 속도 추정은 숨김). 사용 횟수(예: Premium 395/1900)와 한도 초과 횟수 표시, Free 요금제 지원, 계정별 GitHub 로그인 선택
- 예약 갱신 성공 직후 카운트다운이 잠깐 "리셋까지 리셋 대기"로 잘못 보이던 문제 수정: "새 창 시작됨 · 확인 중…"으로 표시 후 재조회
- 버그 수정: 백신/인덱서가 상태 파일을 잠깐 잠그고 있으면 저장이 실패하며 앱이 로그 없이 조용히 종료되던 문제 (재시도 + 전역 예외 처리기 추가)

## v0.5.4

- 버그 수정: 예약 갱신이 막 새 5시간 주기를 시작시킨 직후에도 위젯/칩이 여전히 "갱신 가능"으로 잘못 표시되던 문제

## v0.5.3

- 중복 실행 방지: Mutex로 이미 실행 중인 인스턴스를 감지해 새 프로세스는 곧바로 종료하고 기존 창을 앞으로 가져옴
- 배포 파일 이름을 저장소 이름과 통일: `UsageMonitorWpf.exe` → `AIUsageMonitor.exe`

## v0.5.2

- 알림 / 예약 갱신 버튼에 활성 상태 강조색 추가: 켜짐/예약됨 상태를 텍스트뿐 아니라 색으로도 구분

## v0.5.1

- 업데이트 확인 버그 수정: .NET이 자동으로 붙이는 `+<git커밋해시>` 버전 접미사 때문에 실제 배포 빌드에서는 새 버전이 있어도 항상 "최신 버전"으로 오판하던 문제

## v0.5.0

- GitHub Releases 기반 업데이트 확인 기능 추가: 실행 후 자동으로 한 번, 또는 설정 탭에서 수동으로 최신 버전을 확인
- 새 버전이 있으면 알림으로 안내하고, [다운로드]를 누르면 릴리스 zip을 다운로드 폴더에 받아 SHA256으로 무결성을 검증한 뒤 탐색기로 보여줌
- 앱을 자동으로 종료·교체·재시작하지 않음 — 설치는 항상 사용자가 직접 압축 해제

## v0.4.0

- 커스텀 테마 색상 입력을 Sheets 스타일 팔레트 색상 피커로 교체(호버 실시간 미리보기, 최근 색상 공유, 기본값 되돌리기)
- 작업표시줄 칩 투명도를 미니 위젯과 분리된 별도 설정으로 분리
- 위젯 / 칩 우클릭 메뉴에 "종료" 항목 추가
- macOS 프리뷰 프로젝트(`UsageMonitorMac`) 추가: 기존 WPF 앱과 분리된 net8.0 크로스플랫폼 코어(Claude/Codex 수집기, macOS 로그인 파일 탐색, state/history 저장, 로컬 대시보드, 예약 갱신 dry-run). 아직 네이티브 UI는 없음

## v0.3.0

- 예약 갱신 (시간 지정 · 지연 · 반복 · 재시도 · 절전 처리 · 실행 로그)
- 가장자리 도킹 · 폴딩 · Auto-hide Handle, 투명도
- 멀티 계정 관리 화면, 계정별 표시 위치, 로그인 유도
- 공식 사용량 엔드포인트 수집, Collector fallback, 필드별 출처
- 사용 기록 그래프, 사용 속도, 한도 예측, 리셋 타임라인
- 한국어 / English, 다크 테마, Spoqa Han Sans Neo, 앱 · 트레이 아이콘
- Windows 시작 시 자동 실행

## v0.1.0

Initial Preview

- Claude Code / Codex 수동 스냅샷
- 리셋 타이머
- Mini Mode
- 기본 설정
