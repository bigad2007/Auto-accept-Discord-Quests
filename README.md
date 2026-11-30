<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=ORION&fontSize=64&fontColor=00F5D4&desc=Discord%20Quest%20Auto%20Runner%20%C2%B7%20v4.11.5&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="ORION" width="100%" />

# 🎯 Orion — Discord Quest Auto Runner

**디스코드 퀘스트를 골라서, 동영상 시청·게임 플레이·스트리밍·도전과제까지 자동으로 진행합니다.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/버전-v4.11.5-00F5D4?style=for-the-badge&labelColor=000000" alt="v4.11.5" />
<img src="https://img.shields.io/badge/용도-교육·연구-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 핵심 기능

| 기능 | 설명 |
|---|---|
| 🖥️ 전용 UI 패널 | 디스코드 화면 위에 뜨는 상태 패널 + 로그 콘솔(최대 60줄) + 진행률 |
| ✅ 퀘스트 선택 | 자동화 가능한 퀘스트만 골라 체크박스로 선택, 유형 필터 지원 |
| 🎬 4가지 작업 자동화 | 동영상 시청 · 게임 플레이 · 스트리밍 · 도전과제 유형을 각각 처리 |
| 🎮 프로세스 위장 | 디스코드 메모리의 게임 목록을 패치해 "실행 중"으로 보이게 함 |
| 🚦 요청 큐 | 요청을 직렬화하고 429(요청 제한)에는 지수 백오프로 재시도 |
| 🛡️ 안전장치 | 작업당 최대 25분, 연속 실패 5회, 하트비트 응답 90초 한도에서 중단 |
| 🔊 사운드 알림 | Web Audio로 진행·완료 알림음 (선택) |

---

## 🧠 작동 원리

이 스크립트는 **디스코드 데스크톱 앱의 개발자 도구**에서 실행됩니다. 브라우저 버전이 아니라 데스크톱 앱이어야 하는 이유는, 내부 모듈(`QuestStore`, `RunStore`, `API`)과 프로세스 목록에 접근해야 하기 때문입니다.

```mermaid
flowchart TD
    A["스크립트 실행<br/>동의 모달 표시"] --> B{"사용 권한 동의?"}
    B -->|"거부 · 시간 초과"| Z["종료"]
    B -->|"승인"| C["내부 모듈 탐색<br/>QuestStore · RunStore · API · Router"]
    C -->|"실패"| Z2["디스코드 데스크톱 앱이 필요하다는 안내"]
    C --> D["사용 가능한 퀘스트 수집"]
    D --> E["만료 · 직접 플레이 필요 퀘스트 제외"]
    E --> F["퀘스트 선택 UI 표시"]
    F --> G["선택된 퀘스트를 작업 큐에 넣기"]
    G --> H["작업 1건 시작"]
    H --> I["Enroll 요청<br/>POST /quests/:id/enroll"]
    I --> J{"작업 유형"}
    J -->|"동영상"| K["video-progress 요청 반복"]
    J -->|"게임"| L["RunStore 패치로 가짜 게임 프로세스 등록"]
    J -->|"스트리밍"| L
    J -->|"도전과제"| M["스트림 키로 heartbeat 반복"]
    L --> N["heartbeat 요청 반복<br/>진행도 수신"]
    K --> O{"목표 달성?"}
    M --> O
    N --> O
    O -->|"아니오"| P{"제한 시간 · 실패 한도 초과?"}
    P -->|"아니오"| N
    P -->|"예"| Q["실패 처리 · RunStore 원복"]
    O -->|"예"| R["terminal heartbeat 전송<br/>프로세스 정리"]
    R --> S{"자동 수령 켜짐?"}
    S -->|"예"| T["POST /quests/:id/claim-reward"]
    S -->|"아니오"| U["수령 버튼 표시 · 대기"]
    T --> V["다음 작업으로"]
    U --> V
```

### 작업 유형별 처리 방식

| 유형 | 서버에 보내는 요청 | 설명 |
|---|---|---|
| `WATCH_VIDEO` | `POST /quests/:id/video-progress` | 타임스탬프를 진행시키며 시청 기록 전송 |
| `PLAY_ON_DESKTOP` | `POST /quests/:id/heartbeat` + RunStore 패치 | **가짜 게임 프로세스**를 메모리에 등록해 실행 중인 것처럼 보이게 하고, 하트비트를 반복 |
| `STREAM_ON_DESKTOP` | 같음 | 스트리밍용 키로 같은 방식 진행 |
| `ACHIEVEMENT_IN_ACTIVITY` | `POST /quests/:id/heartbeat` (stream_key) | 도전과제 진행도를 서버 응답에서 읽어 목표까지 반복 |

### RunStore 패치가 하는 일

디스코드는 게임이 실행 중인지 로컬 프로세스 목록으로 판단합니다. 스크립트는 그 목록을 돌려주는 함수들을 감싸서, **자기가 만든 가짜 항목을 배열에 끼워 넣습니다.**

```text
getRunningGames()          → 실제 목록 + 가짜 게임
getGameForPID(pid)         → 가짜 PID면 가짜 게임 반환
getVisibleGame()           → 가짜 게임을 우선 반환
getVisibleRunningGames()   → 목록에 추가
getCandidateGames()        → 목록에 추가
getRunningDiscordApplicationIds() → 앱 ID 집합에 추가
```

patch를 끄면 원본 함수를 그대로 되돌립니다. 작업이 끝나면 프로세스 항목을 지우고 `terminal: true` 하트비트를 한 번 보내 진행을 확정합니다.

### 요청 큐(Throttle)

- 모든 API 호출은 **하나의 큐**를 통과합니다. 동시에 여러 요청을 쏘지 않습니다.
- 429를 받으면 서버가 준 `retry_after`(없으면 지수 백오프)만큼 기다렸다가 **최대 3회** 재시도합니다.
- 전역 rate limit(`global: true`)이면 큐 맨 앞으로 되돌려 순서를 지킵니다.
- 작업 사이에 1~30분 무작위 대기를 넣는 옵션(`randomDelay`)도 있습니다.

### 안전 한도

| 상수 | 값 | 의미 |
|---|---|---|
| `MAX_TIME` | 25분 | 작업 1건의 최대 진행 시간 |
| `MAX_TASK_FAILURES` | 5 | 연속 네트워크 실패 허용 횟수 |
| `MAX_RETRIES` | 3 | 429 등 일시 오류 재시도 횟수 |
| `HEARTBEAT_GRACE` | 90초 | 하트비트 무응답 허용 시간 |
| `PLAY_SESSION_TAIL_MIN` | 2분 | 목표 달성 후 가짜 프로세스를 유지하는 추가 시간 |

---

## 🗂️ 구조

```text
Auto-accept-Discord-Quests/
├── Auto-accept Discord quests(korea).js     # 한국어 UI 버전
├── Auto-accept Discord quests(english).js   # English UI 버전
└── README.md
```

두 파일은 **UI 문구 언어만 다르고 동작은 같습니다.** (약 2,100줄 / 2,900줄)

---

## 🚀 사용법

1. **디스코드 데스크톱 앱**을 실행합니다. (웹 버전 불가)
2. `Ctrl + Shift + I`로 개발자 도구를 열고 **Console** 탭으로 갑니다.
3. 붙여넣기가 막혀 있으면 `allow pasting`(한국어: `붙여넣기 허용`)을 입력합니다.
4. 원하는 언어 파일의 내용을 통째로 복사해 붙여넣고 Enter.
5. 처음 뜨는 **동의 모달**에서 범위를 확인하고 승인합니다.
6. 퀘스트 목록에서 진행할 항목을 체크하고 시작합니다. 유형 필터로 원하는 종류만 고를 수 있습니다.
7. 패널의 로그 콘솔에서 진행 상황을 확인합니다. 중지 버튼을 누르면 패치가 원복됩니다.

### 설정 값 (`CONFIG`)

| 항목 | 기본값 | 설명 |
|---|---|---|
| `HIDE_ACTIVITY` | `false` | 퀘스트 진행 중 프로필의 "게임 플레이 중" 표시를 숨길지 |
| `PLAY_SESSION_TAIL_MIN` | `2` | 목표 달성 후 프로세스 유지 시간(분, 40~100% 무작위) |
| `MAX_LOG_ITEMS` | `60` | 콘솔에 남길 로그 줄 수 |

### 실행 중 옵션

| 옵션 | 기본 | 설명 |
|---|---|---|
| `autoEnroll` | 켜짐 | 시작 전 자동 수락 |
| `autoClaim` | 꺼짐 | 완료 후 보상 자동 수령 |
| `playSound` | 꺼짐 | 완료 알림음 |
| `randomDelay` | 꺼짐 | 퀘스트 사이 1~30분 무작위 대기 |

---

## ⚠️ 주의

- **계정 제재 위험:** 클라이언트 메모리 조작과 API 자동 호출은 디스코드 이용약관 위반으로 판단될 수 있습니다. 사용은 전적으로 본인 책임입니다.
- 이 스크립트는 **디스코드 데스크톱 앱 전용**입니다. 내부 모듈 구조가 바뀌면 동작하지 않을 수 있습니다.
- 일부 퀘스트는 자동화가 불가능합니다(직접 플레이·결제·특정 계정 필요 등). 스크립트는 이런 퀘스트를 목록에서 제외하고 이유를 표시합니다.
- 보상 지급 여부는 디스코드가 결정합니다. 진행도가 100%가 되어도 수령이 거부될 수 있습니다.
- 계정 잔액·진행 상황을 서버에 요청하므로, 실행 중에는 네트워크를 끊지 마세요.
- 실행 중에는 디스코드 창을 닫지 마세요. 닫으면 패치가 풀리고 작업이 중단됩니다.

---

## 📄 라이선스 & 면책

- 저작권은 **비가드(Bigad)** 에게 있습니다. 무단 복제·재배포·수정 후 2차 배포를 금합니다.
- 이 프로젝트는 **교육 및 연구 목적**으로 제작되었습니다. 사용으로 인한 계정 제재·보상 미지급 등에 대해 제작자는 책임지지 않습니다.

---

<div align="center">

### 🔗 만든 사람

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 교육 및 연구 목적</sub>

</div>

<details>
<summary><b>🇺🇸 English</b></summary>

### Orion — Discord Quest Auto Runner (v4.11.5)

A console script for the **Discord desktop app** that runs selected Discord quests automatically: watch-video, play-on-desktop, stream-on-desktop, and activity achievements.

**How it works** — after a consent modal, it locates the client's internal modules (`QuestStore`, `RunStore`, `API`, `Router`), lists quests, and drops ones that are expired or require manual play. For each selected quest it sends `enroll`, then per type: `video-progress` for videos, or repeated `heartbeat` calls with a stream key for achievements. For game/stream quests it additionally **patches `RunStore`** (`getRunningGames`, `getGameForPID`, `getVisibleGame`, `getVisibleRunningGames`, `getCandidateGames`, `getRunningDiscordApplicationIds`) so a synthetic process looks like a running game. Progress is read back from the heartbeat response; at target it sends a `terminal` heartbeat, removes the fake process, restores the original functions, and optionally claims the reward.

**Safety rails** — all API calls go through one serialized queue with exponential backoff on 429 (max 3 retries), a 25-minute cap per task, a 5-consecutive-failure limit, and a 90-second heartbeat grace period.

**Use** — Discord desktop app only. Open DevTools (`Ctrl+Shift+I`) → Console, type `allow pasting` if blocked, paste the file (Korean or English UI), accept the consent modal, pick quests, start. Closing the client or pressing stop restores the patched functions.

> Educational and research purposes only. Memory patching and automated API calls may violate Discord's Terms of Service and risk account action. Rewards are granted at Discord's discretion.

</details>
