# Mac 開発準備ガイド（Phase 6）

## 0. 対象
このZIPを展開して、他の既存プロジェクトと別の場所に配置する。例: `~/Developer/lingotale`。既存の同名フォルダを上書きしない。ローカル文書のみ。外部サービス、Node/Python依存、PoCは後続。

## 1. Finder とターミナル
ダウンロードしたZIPをダブルクリック。展開された `lingotale` をホーム配下の `Developer` フォルダ（なければ作成）へ移動する。ターミナル（Spotlightで検索）を開く。
```sh
cd ~/Developer/lingotale
pwd
ls -la
git --version
python3 --version
node --version
npm --version
codex --version
```
コマンド未検出は未準備として控える。今回は依存を入れない。Gitがない場合はAppleの `xcode-select --install` で無料Command Line Toolsの導入を本人が選択可。Node/FFmpeg/DB CLI等の導入はPhase 7以降に確定。

## 2. Git初期化（新規フォルダのみ）
`ls -la` で `.git` がないことを確認してから。
```sh
git init -b main
git status --short
git add -- AGENTS.md README.md PROJECT_STATUS.md .gitignore .env.example docs tasks prompts .agents
git diff --cached --stat
git diff --cached
```
`q` でページャ終了。秘密、個人データ、意図しないファイルがないことを確認してから次へ。
```sh
git commit -m "docs: establish approved specifications and Phase 6 guardrails"
git status
```
Gitユーザー設定を要求されたらローカルの `git config user.name` / `git config user.email` を本人が設定（GitHub noreply可）。

## 3. 非公開GitHub（本人が行う場合のみ）
GitHub https://github.com/new で `lingotale`、Private、README/.gitignore/licenseの自動追加なしで空リポジトリを作る。既存名なら別名にする。作成画面のHTTPS URLをコピー。
```sh
git remote add origin <GitHubのHTTPS URLに置き換える>
git remote -v
git push -u origin main
```
上の `<...>` を含む例はそのまま実行しない。認証が必要なら公式 GitHub CLI (`gh auth login`) またはGitHub Desktopの既存認証を使う。トークンをコマンド・チャット・URLに貼らない。GitHub画面でPrivateとファイル一覧を確認。ActionsやPagesは有効化しない。

## 4. VS Code / Codex
VS Codeの File > Open Folder で `~/Developer/lingotale` を開く。CodexはChatGPTデスクトップアプリのCodexを選び同じローカルフォルダを開くか、既存CLIを利用。CLIなら次のコマンド（read-only、確認は都度）。
```sh
cd ~/Developer/lingotale
codex --sandbox read-only --ask-for-approval on-request
```
ChatGPTアカウントで認証。読み取り専用を確認（CLI `/permissions`, `/status`）。ネットワーク/外部アプリ/MCP/自動承認/フルアクセスは使わない。権限を増やす要求は拒否。既存の全体設定があれば確認し、このために上書きしない。CLIがなければ公式 https://developers.openai.com/codex/cli の手順で本人が導入するかデスクトップ版を使用。既存AGENTS.mdがあるため `/init` は不要。

`prompts/phase6-readonly.md` の全文を送信。Skillsの認識が不明なときは `/skills`（CLI）またはSkills UIを確認。表示されなければ新しいセッションで確認。初回報告をこのChatGPTの設計チャットへ返す。GitHubにpushしたあとも `git status` が変わらないことを確認。

## 5. 完了チェック
- [ ] ローカルに配置、Git初期化、秘密なし。
- [ ] 非公開GitHubに保存（必要なら本人がpush）。
- [ ] Codex read-onlyでAGENTS.md・設計書・Skillsを認識。
- [ ] 初回報告と設計の矛盾を確認、未実施は未実施と表示。
- [ ] 本実装・PoC・課金・外部環境作成なし。
- [ ] Phase 6完了を本人承認。Phase 7は別途承認。

## 公式資料
https://developers.openai.com/codex/guides/agents-md
https://developers.openai.com/codex/skills
https://developers.openai.com/codex/cli
https://learn.chatgpt.com/docs/agent-approvals-security
https://docs.github.com/en/migrations/importing-source-code/using-the-command-line-to-import-source-code/adding-locally-hosted-code-to-github
