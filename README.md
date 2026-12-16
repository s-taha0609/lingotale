# LingoTale（仮称）

ドイツ語A1–C2の1〜2分の連続物語を毎朝6時（JST）に楽しむ個人用リスニングPWA。白と深緑、ポッドキャスト形式。iPhone・PC同期、月500円以内。将来の多言語化を想定。

## 現在地
Phase 6は完了承認済み。Phase 7は開発計画の完了承認済み。PLAN-01・PLAN-02は受入完了。PoC全7件は未承認・未実施、DEV全19件は未承認・未開始。次の個別承認候補はPOC-03。

- [現在の進捗](PROJECT_STATUS.md)
- [設計文書一覧](docs/INDEX.md)
- [Macセットアップ](docs/setup-mac.md)
- [Codex初回プロンプト](prompts/phase6-readonly.md)
- [AI開発ルール](AGENTS.md)

## 予定構成
`apps/web/`、`pipeline/`、`packages/contracts/`、`supabase/migrations/`、`tests/`、`.github/workflows/` は将来の作成先。現時点では作らない。`docs/` は仕様、`tasks/` はタスク、`.agents/skills/` は再利用手順、`prompts/` はCodexへの指示。

## 禁止事項
APIキーを置かない。外部サービス契約・DB作成・実装・PoC・CI起動・公開は別途承認まで実施しない。GitHubは非公開。ユーザーが設定した本番データを扱わない。
