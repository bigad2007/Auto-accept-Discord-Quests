<div align="center">

<p><a href="README.md">English</a> · <a href="README.ko.md">한국어</a> · <b>日本語</b> · <a href="README.zh.md">中文</a></p>

<img src="https://capsule-render.vercel.app/api?type=rect&height=150&color=0:000000,50:0d0221,100:000000&text=ORION&fontSize=64&fontColor=00F5D4&desc=Discord%20%E3%82%AF%E3%82%A8%E3%82%B9%E3%83%88%E8%87%AA%E5%8B%95%E5%AE%9F%E8%A1%8C%20%C2%B7%20v4.11.5&descAlignY=73&descSize=15&stroke=9B5DE5&strokeWidth=1" alt="ORION" width="100%" />

# 🎯 Orion — Discord Quest Auto Runner

**Discord のクエストを選んで、動画視聴・ゲームプレイ・配信・実績まで自動で進めます。**

<img src="https://img.shields.io/badge/JavaScript-00F5D4?style=for-the-badge&logo=javascript&logoColor=000000" alt="JavaScript" />
<img src="https://img.shields.io/badge/Discord_Desktop-9B5DE5?style=for-the-badge&logo=discord&logoColor=000000" alt="Discord Desktop" />
<img src="https://img.shields.io/badge/Version-v4.11.5-00F5D4?style=for-the-badge&labelColor=000000" alt="v4.11.5" />
<img src="https://img.shields.io/badge/Use-Educational-9B5DE5?style=for-the-badge&labelColor=000000" alt="Educational" />

</div>

---

## ✨ できること

| 機能 | 内容 |
|---|---|
| 🖥️ 専用パネル | Discord 画面の上に出る状態パネル + ログコンソール (最大60行) + 進捗表示 |
| ✅ クエスト選択 | 自動化できるクエストだけをチェックボックスで選択、種類フィルター付き |
| 🎬 4種類のタスク | 動画視聴 · ゲームプレイ · 配信 · 実績をそれぞれ処理 |
| 🎮 プロセス偽装 | Discord のメモリ上のゲーム一覧を書き換えて「実行中」に見せる |
| 🚦 リクエストキュー | リクエストを直列化し、429 (レート制限) は指数バックオフで再試行 |
| 🛡️ 安全装置 | タスクあたり最大25分、連続失敗5回、ハートビート応答90秒で停止 |
| 🔊 サウンド通知 | Web Audio で進捗・完了の通知音 (任意) |

---

## 🧠 しくみ

このスクリプトは **Discord デスクトップアプリの開発者ツール**で実行します。ブラウザ版ではなくデスクトップアプリが必要なのは、内部モジュール (`QuestStore`, `RunStore`, `API`) とプロセス一覧にアクセスするためです。

```mermaid
flowchart TD
    A["スクリプト実行<br/>同意モーダルを表示"] --> B{"利用に同意?"}
    B -->|"拒否 · タイムアウト"| Z["終了"]
    B -->|"承認"| C["内部モジュールを探索<br/>QuestStore · RunStore · API"]
    C -->|"失敗"| Z2["Discord デスクトップアプリが必要と案内"]
    C --> D["利用可能なクエストを収集"]
    D --> E["期限切れ · 手動プレイ必須のクエストを除外"]
    E --> F["クエスト選択 UI を表示"]
    F --> G["選択したクエストをタスクキューへ"]
    G --> H["タスクを1件開始"]
    H --> I["Enroll リクエスト<br/>POST /quests/:id/enroll"]
    I --> J{"タスクの種類"}
    J -->|"動画"| K["video-progress リクエストを繰り返す"]
    J -->|"ゲーム"| L["RunStore をパッチして偽のゲームプロセスを登録"]
    J -->|"配信"| L
    J -->|"実績"| M["ストリームキーで heartbeat を繰り返す"]
    L --> N["heartbeat リクエストを繰り返す<br/>進捗を受信"]
    K --> O{"目標達成?"}
    M --> O
    N --> O
    O -->|"いいえ"| P{"制限時間 · 失敗上限を超過?"}
    P -->|"いいえ"| N
    P -->|"はい"| Q["失敗処理 · RunStore を復元"]
    O -->|"はい"| R["terminal heartbeat を送信<br/>プロセスを片付け"]
    R --> S{"自動受取が有効?"}
    S -->|"はい"| T["POST /quests/:id/claim-reward"]
    S -->|"いいえ"| U["受取ボタンを表示して待機"]
    T --> V["次のタスクへ"]
    U --> V
```

### 種類ごとの処理

| 種類 | サーバーへ送るリクエスト | 説明 |
|---|---|---|
| `WATCH_VIDEO` | `POST /quests/:id/video-progress` | タイムスタンプを進めながら視聴記録を送信 |
| `PLAY_ON_DESKTOP` | `POST /quests/:id/heartbeat` + RunStore パッチ | **偽のゲームプロセス**をメモリに登録して実行中に見せ、ハートビートを繰り返す |
| `STREAM_ON_DESKTOP` | 同上 | 配信用のキーで同じ方式 |
| `ACHIEVEMENT_IN_ACTIVITY` | `POST /quests/:id/heartbeat` (stream_key) | 実績の進捗をサーバー応答から読み、目標まで繰り返す |

### RunStore パッチがすること

Discord はゲームが実行中かどうかをローカルのプロセス一覧で判断します。スクリプトはその一覧を返す関数を包み、**自分で作った偽の項目を配列に差し込みます**。

```text
getRunningGames()          → 実際の一覧 + 偽のゲーム
getGameForPID(pid)         → 偽の PID なら偽のゲームを返す
getVisibleGame()           → 偽のゲームを優先して返す
getVisibleRunningGames()   → 一覧に追加
getCandidateGames()        → 一覧に追加
getRunningDiscordApplicationIds() → アプリ ID 集合に追加
```

パッチを切ると元の関数にそのまま戻します。タスクが終わるとプロセス項目を消し、`terminal: true` のハートビートを1回送って進捗を確定します。

### リクエストキュー (Throttle)

- すべての API 呼び出しは**1つのキュー**を通ります。同時に複数のリクエストを投げません。
- 429 を受けたら、サーバーの `retry_after`(なければ指数バックオフ) だけ待って**最大3回**再試行します。
- 全体レート制限 (`global: true`) の場合はキューの先頭に戻して順序を守ります。
- タスク間に1〜30分のランダム待機を入れるオプション (`randomDelay`) もあります。

### 安全上限

| 定数 | 値 | 意味 |
|---|---|---|
| `MAX_TIME` | 25分 | タスク1件の最大進行時間 |
| `MAX_TASK_FAILURES` | 5 | 連続ネットワーク失敗の許容回数 |
| `MAX_RETRIES` | 3 | 429 などの一時エラーの再試行回数 |
| `HEARTBEAT_GRACE` | 90秒 | ハートビート無応答の許容時間 |
| `PLAY_SESSION_TAIL_MIN` | 2分 | 目標達成後に偽プロセスを維持する追加時間 |

---

## 🗂️ 構成

```text
Auto-accept-Discord-Quests/
├── Auto-accept Discord quests(korea).js     # 韓国語 UI 版
├── Auto-accept Discord quests(english).js   # English UI 版
└── README.md
```

2つのファイルは **UI 文言の言語だけが違い、動作は同じです** (約2,100行 / 2,900行)。

---

## 🚀 使い方

1. **Discord デスクトップアプリ**を起動します。(ブラウザ版は不可)
2. `Ctrl + Shift + I` で開発者ツールを開き、**Console** タブへ。
3. 貼り付けがブロックされている場合は `allow pasting`(日本語: `貼り付けを許可`) を入力します。
4. 使いたい言語のファイルの内容を丸ごとコピーして貼り付け、Enter。
5. 最初に出る**同意モーダル**で範囲を確認して承認します。
6. クエスト一覧で進めたい項目にチェックして開始します。種類フィルターで絞り込めます。
7. パネルのログコンソールで進行を確認します。停止ボタンを押すとパッチが元に戻ります。

### 設定値 (`CONFIG`)

| 項目 | 既定値 | 説明 |
|---|---|---|
| `HIDE_ACTIVITY` | `false` | クエスト進行中にプロフィールの「ゲームプレイ中」表示を隠すか |
| `PLAY_SESSION_TAIL_MIN` | `2` | 目標達成後にプロセスを維持する時間 (分、40〜100% でランダム) |
| `MAX_LOG_ITEMS` | `60` | コンソールに残すログ行数 |

### 実行中のオプション

| オプション | 既定 | 説明 |
|---|---|---|
| `autoEnroll` | オン | 開始前に自動で受諾 |
| `autoClaim` | オフ | 完了後に報酬を自動受取 |
| `playSound` | オフ | 完了通知音 |
| `randomDelay` | オフ | クエスト間に1〜30分のランダム待機 |

---

## ⚠️ 注意

- **アカウント制裁のリスク:** クライアントのメモリ操作と API の自動呼び出しは、Discord の利用規約違反と判断される可能性があります。使用はすべて自己責任です。
- このスクリプトは **Discord デスクトップアプリ専用**です。内部モジュールの構造が変わると動作しないことがあります。
- 一部のクエストは自動化できません (手動プレイ・決済・特定アカウントが必要など)。スクリプトはそうしたクエストを一覧から除外し、理由を表示します。
- 報酬が付与されるかは Discord が決めます。進捗が100%になっても受取が拒否されることがあります。
- アカウントの残高や進行状況をサーバーに問い合わせるため、実行中にネットワークを切らないでください。
- 実行中に Discord のウィンドウを閉じないでください。閉じるとパッチが外れて作業が止まります。

---

## 📄 ライセンス & 免責

- 著作権は **비가드 (Bigad)** にあります。無断の複製・再配布・改変後の再配布を禁じます。
- このプロジェクトは**教育および研究目的**で制作されました。使用によるアカウント制裁や報酬の未付与について、制作者は責任を負いません。

---

<div align="center">

### 🔗 作った人

<a href="https://www.youtube.com/@Bigad2007"><img src="https://img.shields.io/badge/YouTube-FF0033?style=for-the-badge&logo=youtube&logoColor=FFFFFF" alt="YouTube" /></a>
<a href="https://discord.gg/bE5fAxyNWj"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=FFFFFF" alt="Discord" /></a>

<sub>© 2026 <b>Bigad</b> (비가드) · 教育および研究目的</sub>

</div>
