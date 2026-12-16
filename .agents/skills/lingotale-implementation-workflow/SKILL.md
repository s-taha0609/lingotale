---
name: lingotale-implementation-workflow
description: 明示的に承認された実装タスクに限り計画・テスト設計・実装・修正を進める。Phase 6では使用して実装しない。
---

# lingotale-implementation-workflow

AGENTS.mdとPROJECT_STATUS.mdに従う。Skillは実行許可を与えない。

1. ゲート確認。承認なしなら停止。git statusで変更を確認し対象外ファイルを保護。
2. 計画と正常/異常/境界テストを設計。仕様の不明点は確認。
3. 承認済み範囲のみ最小限実装。共通契約・依存追加は事前承認。
4. レビュー用Skillで独立レビューを依頼（可能な環境のみ）。修正後に許可されたテストと再レビュー。2〜3回で解決しなければ報告。
5. 品質チェックと変更報告。勝手にcommit/push/mergeしない。
