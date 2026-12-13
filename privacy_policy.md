# TaskCycle プライバシーポリシー / Privacy Policy

- **最終更新日 / Last Updated**: 2026-12-13
- **対象アプリ / Application**: TaskCycle（Windows 11 / Android）。Microsoft Store での名称は「TaskCycle Preview」 / listed on Microsoft Store as "TaskCycle Preview"
- **開発者 / Developer**: R12uK1

---

## 日本語（Japanese）

### 1. 基本方針
TaskCycle（以下「本アプリ」）は、ユーザーのプライバシーを最優先に設計された**完全ローカル完結型**のタスク・ToDo・カレンダー・周期イベント管理アプリケーションです。開発者が運営する外部サーバーやクラウドストレージは一切存在せず、本アプリがユーザーの個人情報やアプリ内データを外部へ送信・収集・共有することはありません。

### 2. 端末内に保存されるデータ
本アプリでユーザーが入力・作成した以下のデータは、すべてユーザー自身の端末内にある暗号化ローカルデータベース（AES-256 暗号化 SQLite）にのみ保存されます。
- タスクグループ、タスク、サブタスク、メモ、タグ、リマインダー設定
- クイック ToDo 項目
- CycleKeeper 周期イベントおよび完了履歴
- ローカル AI チャットの会話スレッド・メッセージ・提案履歴
- アプリ設定（テーマ、期限通知基準日数、ローカル LLM 接続設定）

データベースの暗号化鍵（256bit 乱数）は、OS 標準のセキュアストレージ（Windows 資格情報マネージャー / Android Keystore）によって保護されます。

### 3. ネットワーク通信（Ollama ローカル / プライベート LAN 接続）
- 本アプリは、既定状態では一切の外部通信を行いません。
- ユーザーが設定画面で **Ollama** 接続を明示的に構成した場合に限り、ユーザーが指定したローカルホスト（例: `http://127.0.0.1:11434`）または同一プライベート LAN 内（RFC1918 プライベート IP / `*.local`）の Ollama サーバーと通信し、AI チャット応答を生成します。
- セキュリティ保護（SSRF 防止）のため、パブリック IP や外部ドメインへの接続はアプリ側で拒否します。
- 通信先の Ollama サーバーはユーザー自身が管理する環境であり、開発者は一切の通信内容を取得・閲覧しません。

### 4. 第三者提供・解析ツール・広告
本アプリは、広告 SDK、アクセス解析（テレメトリ）、クラッシュレポート自動送信、外部クラウド AI API を一切使用していません。

### 5. データのバックアップと削除
- ユーザーは設定画面の「バックアップ・復元を開く」から、いつでもアプリ内データを平文 JSON ファイルとしてエクスポート・インポートできます。エクスポートしたファイルの管理はユーザーの責任で行ってください。
- Microsoft Store（MSIX）版および Android 版では、アプリをアンインストールすると端末内のアプリデータが削除されます。必要に応じて事前に JSON バックアップを取得してください。

### 6. 改定およびお問い合わせ
本ポリシーの内容は、法令や機能変更に応じて改定される場合があります。本アプリに関するお問い合わせと不適切な AI 応答の報告は、GitHub の次のページ（Issues）で受け付けます。

<https://github.com/R12uK1/taskcycle-preview-support/issues>

Issues に書いた内容は**誰でも閲覧できる形で公開されます**。個人情報やタスクの内容は書かないでください。投稿には GitHub アカウントが必要で、GitHub 上での情報の取り扱いには GitHub のプライバシーポリシーが適用されます。

---

## English

### 1. Overview
TaskCycle ("the App") is a **fully local, offline-first** task, ToDo, calendar, and recurring event management application designed with user privacy as a top priority. The developer does not operate any backend servers or cloud storage, and the App does not collect, transmit, sell, or share any personal information or user data with the developer or third parties.

### 2. Data Stored Locally on Your Device
All user-created content—including tasks, subtasks, notes, quick ToDos, recurring events (CycleKeeper), AI chat history, and application settings—is stored solely on your device in an AES-256 encrypted local SQLite database. The 256-bit database encryption key is generated locally and managed securely via the operating system's credential store (Windows Credential Manager / Android Keystore).

### 3. Local / Private LAN Network Communication (Ollama)
- By default, the App makes no network connections.
- Only when the user explicitly configures an **Ollama** endpoint in Settings does the App communicate over HTTP with the user-specified localhost (e.g., `http://127.0.0.1:11434`) or private LAN (RFC1918 / `*.local`) Ollama server to generate AI chat responses.
- Public IP addresses and external internet domains are blocked by the App's SSRF validator. The developer has no access to any prompts or responses processed by your self-hosted Ollama instance.

### 4. Analytics, Telemetry, and Third-Party Services
The App contains no advertising SDKs, no usage analytics or telemetry, no automatic crash reporting, and no cloud AI API integrations.

### 5. Data Backup and Deletion
- Users may manually export or import their data as a local JSON file from Settings. Please store exported JSON files securely.
- Uninstalling the Microsoft Store (MSIX) or Android app deletes locally stored application data from the device. Please create a JSON backup before uninstalling if you wish to keep your data.

### 6. Changes and Contact
This Privacy Policy may be updated as needed to reflect app updates or legal requirements. For inquiries and to report inappropriate AI responses, please use GitHub Issues:

<https://github.com/R12uK1/taskcycle-preview-support/issues>

Anything you post there is **publicly visible**. Do not include personal information or the contents of your tasks. Posting requires a GitHub account, and GitHub's own privacy statement applies to information handled by GitHub.
