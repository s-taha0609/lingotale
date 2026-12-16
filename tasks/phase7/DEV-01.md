# DEV-01 — 開発基盤・依存固定・ローカルCI設定
状態: 未承認・実行禁止 / ゲート: G3 / 2026-12-16

## 目的・背景
PoC承認結果で選定を確定。Node/Python/FFmpeg/DB CLIの対応版を本人承認後固定。React/TS/Vite、Python、lint/typecheck/build/unitのローカルコマンドを整備。CI workflowは自動起動なしの案のみ（実行許可別）。

## 要件・参照
- 要件/受入ID: NF-10,11 SY-01,02
- 正本: `docs/technology.md`、`docs/architecture.md`、`docs/testing.md`
- 共通ルール: `AGENTS.md`、`PROJECT_STATUS.md`、`docs/development-policy.md`、`docs/phase7-development-plan.md`。
- 前提タスク: PLAN-01, PLAN-02, POC-01, POC-02, POC-03, POC-04, POC-05, POC-06, POC-07。全前提の本人承認済み完了を確認（PoCは合格・採用判断が必要）。

## 対象範囲・変更可能な範囲（将来の承認時）
apps/web/の基盤、pipeline/の基盤、ルート設定・lockfile、tests/基盤。共有ファイルは直列。
実際のファイル一覧・新規依存・共有契約変更を実行前に提示。範囲外は別タスクへ。

## 禁止事項
- 現在は実行禁止（G1の読み取り計画のみ、本人の明示指示がある場合は指定文書のみ編集可）。
- 勝手な仕様変更、外部接続、課金、秘密の取得/表示、本番変更、削除、push/merge、他タスク着手を禁止。テストも許可された環境・コマンドに限定。
- 既存の設計値はPoC・承認で確定。品質・予算・iPhone操作要件を独断で緩和しない。


## 使用Skills
`$lingotale-implementation-workflow`, `$lingotale-code-review`, `$lingotale-quality-check`, `$lingotale-ui-review`。Skillsは作業権限を付与しない。

## テスト設計（予定）
現在は設計・計画のみ。以下のテストは将来の予定で未実施。
承認済依存のみでローカルのbuild/lint/typecheck、最小単体テスト。fresh checkoutの再現手順を確認。

## 受入条件
共有設定とlockfileの変更を直列化し、採用版と再現手順を確定する。
固定版とlockfileが存在し、架空の最小ページがbuild可能、秘密なし、コマンドがREADMEに記載。PoC全件承認前は着手不可。
テスト未実施/失敗、未承認依存、未解決の重大問題は合格扱い不可。受入は本人判断。

## レビュー・完了報告
計画→テスト設計→許可内の実行→独立レビュー→修正→テスト→再レビュー→報告。文書のみの作業は文書レビュー。最大2〜3修正サイクル後に未解決なら停止。要件ID、変更ファイル、実行コマンド/環境/結果（未実施も）、レビュー指摘と対応、費用（該当時）、残リスク、正本/ADR更新案を提示。本人承認前に統合・次タスクへ進まない。

## Codexへの個別指示（将来の実行承認後）
「DEV-01 のみを対象とする。AGENTS.md・PROJECT_STATUS.md・本ファイルと参照正本を読み、ゲート・前提・権限を確認。未承認なら計画・確認で停止。承認済みなら指定範囲で計画とテストを提示し、許可された作業のみ行い、結果を報告して停止せよ。」
