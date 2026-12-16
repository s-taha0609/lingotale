---
name: lingotale-task-planning
description: 要件・設計を読み、承認済み範囲の小さなMarkdownタスクを計画する。実装や実行の許可を付与しない。
---

# lingotale-task-planning

AGENTS.mdとPROJECT_STATUS.mdに従う。Skillは実行許可を与えない。

1. AGENTS.mdとPROJECT_STATUS.mdのゲートを確認。タスク作成が許可されていない場合はチャット内の提案のみ。
2. 要件ID、設計の正本、依存関係、対象外、変更可能ファイルを明記。
3. tasks/TEMPLATE.mdに従い、1タスクで一つの検証可能な成果物に分割。PoCと製品実装を別にする。
4. 完了条件・テスト・予算・レビューを記載。未確定仕様は質問として残す。実装を開始しない。
