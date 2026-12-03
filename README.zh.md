<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <a href="README.ja.md">日本語</a> · <b>中文</b></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=ORION&fontSize=64&fontColor=00F5D4&desc=Discord%20%E4%BB%BB%E5%8A%A1%E8%87%AA%E5%8A%A8%E6%89%A7%E8%A1%8C%20%C2%B7%20v4.11.5&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="ORION" width="100%" />

# 🎯 Orion — Discord Quest Auto Runner

**挑选 Discord 任务，自动完成看视频、玩游戏、直播和成就。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Version-v4.11.5-00F5D4?style=for-the-badge&labelColor=000000" alt="v4.11.5" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ 功能

| 功能 | 说明 |
|---|---|
| 🖥️ 专用面板 | Discord 窗口上方的状态面板 + 日志控制台（最多 60 行）+ 进度显示 |
| ✅ 任务选择 | 只列出可自动化的任务，用复选框选择，支持类型筛选 |
| 🎬 四类任务 | 看视频 · 玩游戏 · 直播 · 成就，各自单独处理 |
| 🎮 进程伪装 | 改写 Discord 内存中的游戏列表，让游戏显示为“运行中” |
| 🚦 请求队列 | 串行化请求，遇到 429（限流）按指数退避重试 |
| 🛡️ 安全限制 | 每个任务最多 25 分钟、连续失败 5 次、心跳 90 秒无响应即停止 |
| 🔊 声音提示 | 用 Web Audio 播放进度与完成提示音（可选） |

---

## 🧠 工作原理

脚本在 **Discord 桌面应用的开发者工具**中运行。必须用桌面应用而不是网页版，因为需要访问内部模块（`QuestStore`、`RunStore`、`API`）和进程列表。

```mermaid
flowchart TD
    A["运行脚本<br/>显示同意弹窗"] --> B{"同意使用?"}
    B -->|"拒绝 · 超时"| Z["退出"]
    B -->|"同意"| C["查找内部模块<br/>QuestStore · RunStore · API"]
    C -->|"失败"| Z2["提示需要 Discord 桌面应用"]
    C --> D["收集可用任务"]
    D --> E["排除已过期 · 必须手动游玩的任务"]
    E --> F["显示任务选择界面"]
    F --> G["把选中的任务加入队列"]
    G --> H["开始一个任务"]
    H --> I["Enroll 请求<br/>POST /quests/:id/enroll"]
    I --> J{"任务类型"}
    J -->|"视频"| K["重复 video-progress 请求"]
    J -->|"游戏"| L["改写 RunStore 注册假的游戏进程"]
    J -->|"直播"| L
    J -->|"成就"| M["用直播密钥重复 heartbeat"]
    L --> N["重复 heartbeat 请求<br/>读取进度"]
    K --> O{"达成目标?"}
    M --> O
    N --> O
    O -->|"否"| P{"超过时限 · 失败上限?"}
    P -->|"否"| N
    P -->|"是"| Q["标记失败 · 还原 RunStore"]
    O -->|"是"| R["发送 terminal heartbeat<br/>清理进程"]
    R --> S{"开启自动领取?"}
    S -->|"是"| T["POST /quests/:id/claim-reward"]
    S -->|"否"| U["显示领取按钮并等待"]
    T --> V["下一个任务"]
    U --> V
```

### 各类型的处理方式

| 类型 | 发往服务器的请求 | 说明 |
|---|---|---|
| `WATCH_VIDEO` | `POST /quests/:id/video-progress` | 推进时间戳并上报观看进度 |
| `PLAY_ON_DESKTOP` | `POST /quests/:id/heartbeat` + RunStore 改写 | 在内存中注册**假的游戏进程**让它看起来在运行，然后重复心跳 |
| `STREAM_ON_DESKTOP` | 同上 | 用直播密钥走同样的方式 |
| `ACHIEVEMENT_IN_ACTIVITY` | `POST /quests/:id/heartbeat`（stream_key） | 从服务器响应读取成就进度，重复到目标为止 |

### RunStore 改写做了什么

Discord 通过本地进程列表判断游戏是否在运行。脚本包住返回该列表的函数，**把自己造的条目插进数组**。

```text
getRunningGames()          → 真实列表 + 假游戏
getGameForPID(pid)         → 假 PID 返回假游戏
getVisibleGame()           → 优先返回假游戏
getVisibleRunningGames()   → 加入列表
getCandidateGames()        → 加入列表
getRunningDiscordApplicationIds() → 加入应用 ID 集合
```

关闭改写会把原函数原样还原。任务结束时删掉进程条目，再发送一次 `terminal: true` 心跳确认进度。

### 请求队列（Throttle）

- 所有 API 调用都经过**同一个队列**，不会同时发出多个请求。
- 收到 429 时，按服务器给的 `retry_after`（没有则指数退避）等待，**最多重试 3 次**。
- 遇到全局限流（`global: true`）会把请求放回队首以保持顺序。
- 还可以开启 `randomDelay`，在任务之间随机等待 1–30 分钟。

### 安全上限

| 常量 | 值 | 含义 |
|---|---|---|
| `MAX_TIME` | 25 分钟 | 单个任务的最长运行时间 |
| `MAX_TASK_FAILURES` | 5 | 允许的连续网络失败次数 |
| `MAX_RETRIES` | 3 | 429 等临时错误的重试次数 |
| `HEARTBEAT_GRACE` | 90 秒 | 心跳无响应的容忍时间 |
| `PLAY_SESSION_TAIL_MIN` | 2 分钟 | 达成目标后继续保留假进程的时间 |

---

## 🗂️ 结构

```text
Auto-accept-Discord-Quests/
├── Auto-accept Discord quests(korea).js     # 韩语界面版
├── Auto-accept Discord quests(english).js   # English 界面版
└── README.md
```

两个文件**只有界面文案语言不同，行为一致**（约 2,100 行 / 2,900 行）。

---

## 🚀 使用方法

1. 启动 **Discord 桌面应用**（网页版不行）。
2. 按 `Ctrl + Shift + I` 打开开发者工具，切到 **Console** 标签。
3. 如果粘贴被阻止，输入 `allow pasting`（中文：`允许粘贴`）。
4. 复制对应语言文件的全部内容，粘贴后回车。
5. 在首先出现的**同意弹窗**中确认范围并同意。
6. 在任务列表中勾选要做的项目并开始，可用类型筛选。
7. 在面板的日志控制台查看进度。按停止按钮会还原改写。

### 配置（`CONFIG`）

| 项目 | 默认 | 说明 |
|---|---|---|
| `HIDE_ACTIVITY` | `false` | 任务进行中是否隐藏个人资料的“正在玩游戏”状态 |
| `PLAY_SESSION_TAIL_MIN` | `2` | 达成目标后保留进程的时间（分钟，40–100% 随机） |
| `MAX_LOG_ITEMS` | `60` | 控制台保留的日志行数 |

### 运行选项

| 选项 | 默认 | 说明 |
|---|---|---|
| `autoEnroll` | 开 | 开始前自动接受任务 |
| `autoClaim` | 关 | 完成后自动领取奖励 |
| `playSound` | 关 | 完成提示音 |
| `randomDelay` | 关 | 任务之间随机等待 1–30 分钟 |

---

## ⚠️ 注意

- **账号被封禁的风险：** 操作客户端内存和自动调用 API 可能被判定为违反 Discord 服务条款。使用完全由自己承担后果。
- 本脚本**仅适用于 Discord 桌面应用**。内部模块结构变化时可能失效。
- 有些任务无法自动化（需要手动游玩、付费、特定账号等）。脚本会把这类任务从列表中排除并说明原因。
- 是否发放奖励由 Discord 决定。进度达到 100% 也可能被拒绝领取。
- 脚本会向服务器查询账号余额与进度，运行期间不要断网。
- 运行期间不要关闭 Discord 窗口，关闭会让改写失效并中断任务。

---

## 📄 许可与免责

- 版权归 **비가드 (Bigad)** 所有。禁止擅自复制、再分发以及修改后再分发。
- 本项目为**教学与研究目的**制作。因使用导致的账号处罚或奖励未发放，作者不承担责任。

---

<div align="center">

### 🔗 作者

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教学与研究目的</sub>

</div>
