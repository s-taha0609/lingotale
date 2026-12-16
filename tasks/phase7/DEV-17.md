# DEV-17 — 表紙・教材asset検証・保存
状態: 未承認・実行禁止 / ゲート: G3 / 2026-12-16

## 目的・背景
作品固有の表紙1枚、圧縮、権利・由来・hash、private Storage immutable key、完全な音声・JSON・発音参照、staged→verified→ready、孤立asset記録。

## 要件・参照
- 要件/受入ID: CT-10,11 CQ-05 OP-04 NF-09 / AT-02,11
- 正本: `docs/database.md`、`docs/content-guidelines.md`、`docs/architecture.md`、`docs/technology.md`
- 共通ルール: `AGENTS.md`、`PROJECT_STATUS.md`、`docs/development-policy.md`、`docs/phase7-development-plan.md`。
- 前提タスク: DEV-15, DEV-16。全前提の本人承認済み完了を確認（PoCは合格・採用判断が必要）。

## 対象範囲・変更可能な範囲（将来の承認時）
pipeline/providers/image/、asset/、validation/、tests/。
実際のファイル一覧・新規依存・共有契約変更を実行前に提示。範囲外は別タスクへ。

## 禁止事項
- 現在は実行禁止（G1の読み取り計画のみ、本人の明示指示がある場合は指定文書のみ編集可）。
- 勝手な仕様変更、外部接続、課金、秘密の取得/表示、本番変更、削除、push/merge、他タスク着手を禁止。テストも許可された環境・コマンドに限定。
- 既存の設計値はPoC・承認で確定。品質・予算・iPhone操作要件を独断で緩和しない。


## 使用Skills
`$lingotale-implementation-workflow`, `$lingotale-code-review`, `$lingotale-quality-check`。Skillsは作業権限を付与しない。

## テスト設計（予定）
現在は設計・計画のみ。以下のテストは将来の予定で未実施。
mockで欠落asset・hash不一致・壊れた音声/画像・重複upload・private path・再試行。

## 受入条件
公開対象の全素材が検証済みになるまで準備済みと扱わない。
全assetとQA合格でのみready、公開済revision変更不可、容量閾値と生成停止。
テスト未実施/失敗、未承認依存、未解決の重大問題は合格扱い不可。受入は本人判断。

## レビュー・完了報告
計画→テスト設計→許可内の実行→独立レビュー→修正→テスト→再レビュー→報告。文書のみの作業は文書レビュー。最大2〜3修正サイクル後に未解決なら停止。要件ID、変更ファイル、実行コマンド/環境/結果（未実施も）、レビュー指摘と対応、費用（該当時）、残リスク、正本/ADR更新案を提示。本人承認前に統合・次タスクへ進まない。

## Codexへの個別指示（将来の実行承認後）
「DEV-17 のみを対象とする。AGENTS.md・PROJECT_STATUS.md・本ファイルと参照正本を読み、ゲート・前提・権限を確認。未承認なら計画・確認で停止。承認済みなら指定範囲で計画とテストを提示し、許可された作業のみ行い、結果を報告して停止せよ。」
