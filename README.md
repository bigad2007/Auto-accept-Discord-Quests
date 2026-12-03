<div align="center">

<p><b>English</b> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=ORION&fontSize=64&fontColor=00F5D4&desc=Discord%20Quest%20Auto%20Runner%20%C2%B7%20v4.11.5&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="ORION" width="100%" />

# 🎯 Orion — Discord Quest Auto Runner

**Pick the quests you want and it runs them: watch video, play a game, stream, or finish an achievement.**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Version-v4.11.5-00F5D4?style=for-the-badge&labelColor=000000" alt="v4.11.5" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ What it does

| Feature | Detail |
|---|---|
| 🖥️ Dedicated panel | A status panel on top of the Discord window, a log console (up to 60 lines) and a progress readout |
| ✅ Quest selection | Checkbox list of automatable quests only, with a type filter |
| 🎬 Four task types | Watch-video, play-on-desktop, stream-on-desktop and achievement quests, each handled its own way |
| 🎮 Process spoofing | Patches Discord's in-memory game list so a game looks "running" |
| 🚦 Request queue | Serialises requests and retries 429 (rate limit) with exponential backoff |
| 🛡️ Safety limits | Stops at 25 minutes per task, 5 consecutive failures or a 90-second heartbeat timeout |
| 🔊 Sound alerts | Progress and completion sounds through Web Audio (optional) |

---

## 🧠 How it works

The script runs in the **Discord desktop app's developer tools**. It has to be the desktop app rather than the web client because it needs the internal modules (`QuestStore`, `RunStore`, `API`) and the process list.

```mermaid
flowchart TD
    A["Run the script<br/>consent modal appears"] --> B{"Consent given?"}
    B -->|"declined · timed out"| Z["Exit"]
    B -->|"accepted"| C["Find internal modules<br/>QuestStore · RunStore · API"]
    C -->|"failed"| Z2["Ask the user to open the Discord desktop app"]
    C --> D["Collect available quests"]
    D --> E["Drop expired quests and ones that need manual play"]
    E --> F["Show the quest picker"]
    F --> G["Queue the selected quests"]
    G --> H["Start one task"]
    H --> I["Enroll request<br/>POST /quests/:id/enroll"]
    I --> J{"Task type"}
    J -->|"video"| K["Repeat video-progress requests"]
    J -->|"game"| L["Patch RunStore to register a fake game process"]
    J -->|"stream"| L
    J -->|"achievement"| M["Repeat heartbeat with the stream key"]
    L --> N["Repeat heartbeat requests<br/>read progress back"]
    K --> O{"Target reached?"}
    M --> O
    N --> O
    O -->|"no"| P{"Time or failure limit hit?"}
    P -->|"no"| N
    P -->|"yes"| Q["Mark failed · restore RunStore"]
    O -->|"yes"| R["Send terminal heartbeat<br/>clean up the process"]
    R --> S{"Auto-claim enabled?"}
    S -->|"yes"| T["POST /quests/:id/claim-reward"]
    S -->|"no"| U["Show the claim button and wait"]
    T --> V["Next task"]
    U --> V
```

### How each task type is handled

| Type | Requests to the server | Detail |
|---|---|---|
| `WATCH_VIDEO` | `POST /quests/:id/video-progress` | Sends watch progress while advancing the timestamp |
| `PLAY_ON_DESKTOP` | `POST /quests/:id/heartbeat` + RunStore patch | Registers a **fake game process** in memory so the game looks running, then repeats heartbeats |
| `STREAM_ON_DESKTOP` | Same | Same method with a streaming key |
| `ACHIEVEMENT_IN_ACTIVITY` | `POST /quests/:id/heartbeat` (stream_key) | Reads achievement progress from the heartbeat response and repeats until the target |

### What the RunStore patch does

Discord decides whether a game is running from the local process list. The script wraps the functions that return that list and **inserts an entry of its own**.

```text
getRunningGames()          → real list + fake game
getGameForPID(pid)         → fake game for the fake PID
getVisibleGame()           → returns the fake game first
getVisibleRunningGames()   → added to the list
getCandidateGames()        → added to the list
getRunningDiscordApplicationIds() → added to the app ID set
```

Turning the patch off restores the original functions. When a task finishes, the process entry is removed and one `terminal: true` heartbeat confirms the progress.

### The request queue (throttle)

- Every API call passes through **one queue**. Several requests are never in flight at once.
- On a 429 it waits for the server's `retry_after` (or exponential backoff) and retries **up to three times**.
- A global rate limit (`global: true`) sends the request back to the front of the queue to keep the order.
- An optional `randomDelay` waits a random 1–30 minutes between quests.

### Safety limits

| Constant | Value | Meaning |
|---|---|---|
| `MAX_TIME` | 25 minutes | Maximum duration of one task |
| `MAX_TASK_FAILURES` | 5 | Consecutive network failures allowed |
| `MAX_RETRIES` | 3 | Retries for transient errors such as 429 |
| `HEARTBEAT_GRACE` | 90 seconds | How long a silent heartbeat may go |
| `PLAY_SESSION_TAIL_MIN` | 2 minutes | Extra time the fake process stays after the target is met |

---

## 🗂️ Structure

```text
Auto-accept-Discord-Quests/
├── Auto-accept Discord quests(korea).js     # Korean interface
├── Auto-accept Discord quests(english).js   # English interface
└── README.md
```

The two files **differ only in interface language** and behave the same (about 2,100 and 2,900 lines).

---

## 🚀 Usage

1. Start the **Discord desktop app**. (The web client will not work.)
2. Open developer tools with `Ctrl + Shift + I` and go to the **Console** tab.
3. If pasting is blocked, type `allow pasting`.
4. Copy the whole of the file for the language you want, paste it and press Enter.
5. Read the scope in the **consent modal** and accept it.
6. Tick the quests you want and start. The type filter narrows the list.
7. Follow progress in the panel's log console. Stop restores the patched functions.

### Configuration (`CONFIG`)

| Setting | Default | Meaning |
|---|---|---|
| `HIDE_ACTIVITY` | `false` | Hide the "playing a game" status on your profile while quests run |
| `PLAY_SESSION_TAIL_MIN` | `2` | Minutes the process stays after the target (random 40–100%) |
| `MAX_LOG_ITEMS` | `60` | Log lines kept in the console |

### Runtime options

| Option | Default | Meaning |
|---|---|---|
| `autoEnroll` | on | Accept each quest before starting it |
| `autoClaim` | off | Claim the reward when a task completes |
| `playSound` | off | Completion sound |
| `randomDelay` | off | Random 1–30 minute wait between quests |

---

## ⚠️ Cautions

- **Risk of account action:** manipulating client memory and calling APIs automatically may be considered a violation of Discord's Terms of Service. Use is entirely your own responsibility.
- The script is for the **Discord desktop app only**. A change to the internal module structure may break it.
- Some quests cannot be automated (manual play, payment, a specific account requirement). The script excludes them from the list and shows why.
- Discord decides whether a reward is granted. Progress can reach 100% and the claim can still be refused.
- The script asks the server about balances and progress, so do not drop the network while it runs.
- Do not close the Discord window while it runs. Closing it drops the patch and stops the work.

---

## 📄 Licence & disclaimer

- Copyright belongs to **비가드 (Bigad)**. Copying, redistribution and redistribution of modified versions are not permitted.
- This project was built for **educational and research purposes**. The author is not responsible for account action or rewards not being granted as a result of use.

---

<div align="center">

### 🔗 Built by

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · educational and research use</sub>

</div>
