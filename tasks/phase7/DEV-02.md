# DEV-02 — 教材JSON・共通契約・架空fixture
状態: 未承認・実行禁止 / ゲート: G3 / 2026-12-16

## 目的・背景
JSON SchemaとTS/Pythonの検証境界、token char offset（Unicode code point）、句読点、語彙参照、話者・時刻・version・エラー契約、架空fixtureを定義。実教材と区別。

## 要件・参照
- 要件/受入ID: SY-07 CQ-05 TR-01,08 VC-01〜06,10 NF-10 / AT-02
- 正本: `docs/database.md`、`docs/api.md`、`docs/content-guidelines.md`
- 共通ルール: `AGENTS.md`、`PROJECT_STATUS.md`、`docs/development-policy.md`、`docs/phase7-development-plan.md`。
- 前提タスク: DEV-01。全前提の本人承認済み完了を確認（PoCは合格・採用判断が必要）。

## 対象範囲・変更可能な範囲（将来の承認時）
packages/contracts/、関連tests/、fixture。共有契約は直列。
実際のファイル一覧・新規依存・共有契約変更を実行前に提示。範囲外は別タスクへ。

## 禁止事項
- 現在は実行禁止（G1の読み取り計画のみ、本人の明示指示がある場合は指定文書のみ編集可）。
- 勝手な仕様変更、外部接続、課金、秘密の取得/表示、本番変更、削除、push/merge、他タスク着手を禁止。テストも許可された環境・コマンドに限定。
- 既存の設計値はPoC・承認で確定。品質・予算・iPhone操作要件を独断で緩和しない。


## 使用Skills
`$lingotale-implementation-workflow`, `$lingotale-code-review`, `$lingotale-quality-check`。Skillsは作業権限を付与しない。

## テスト設計（予定）
現在は設計・計画のみ。以下のテストは将来の予定で未実施。
TS/Python共通の正常・欠落・不正範囲・重複・unicode・分離動詞fixture。

## 受入条件
公開状態・話順・語彙IDを含むfixtureと共有契約を直列に更新する。
両言語で同じ入力を同じ結果で検証、全参照の整合性、未知version拒否、原文復元。
テスト未実施/失敗、未承認依存、未解決の重大問題は合格扱い不可。受入は本人判断。

## レビュー・完了報告
計画→テスト設計→許可内の実行→独立レビュー→修正→テスト→再レビュー→報告。文書のみの作業は文書レビュー。最大2〜3修正サイクル後に未解決なら停止。要件ID、変更ファイル、実行コマンド/環境/結果（未実施も）、レビュー指摘と対応、費用（該当時）、残リスク、正本/ADR更新案を提示。本人承認前に統合・次タスクへ進まない。

## Codexへの個別指示（将来の実行承認後）
「DEV-02 のみを対象とする。AGENTS.md・PROJECT_STATUS.md・本ファイルと参照正本を読み、ゲート・前提・権限を確認。未承認なら計画・確認で停止。承認済みなら指定範囲で計画とテストを提示し、許可された作業のみ行い、結果を報告して停止せよ。」
