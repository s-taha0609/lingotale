# API・モジュール間契約書
- API v0.1 / Phase 5設計承認済み（2026-12-16） / 2026-12-16。論理契約であり実装済みendpointではない。
- 参照: architecture.md、database.md、requirements.md、ui-ux.md。Supabase SDK/PostgREST/RPCを利用し、独自RESTサーバーを増やさない。実際の型・SQL・バージョンは後続。

## 1. 共通契約
- 全ユーザー操作は有効なSupabaseセッションとallowed_users確認が必要。user_idはサーバーで決定。readはRLS付きviewまたは限定RPC、writeはRPC。引数に任意のowner IDやStorage pathを受け取らない。公開可能データだけを返す。
- 更新操作はrequest_id UUID、必要なexpected_version、restore_epoch（復元前の書込拒否用）を受け取る。成功時は最新versionとserver_nowを返す。現restore_epochの検証後、同一操作・同一request_id+同一payloadは以前の結果。同ID異payloadは拒否。認証・許可は再送時も検証。復元に限る例外は下記。
- 認証・所有権確認を最初に行う。復元要求のみ、現restore_epochの検証前に同一利用者・同一request_id・同一要求内容の成功受領記録を照会する。一致すれば保存済み成功結果を返し、後続の復元があっても現在の状態は変更しない。同一IDで異なる内容は拒否する。他利用者の記録は取得できない。記録がなければ通常のrestore_epoch・確認・有効期限を検証し、期限切れ要求を新規実行しない。復元と成功受領記録は同一トランザクションで保存する。過去の成功結果を受け取ったクライアントは最新状態を再取得し、返却された過去状態を適用しない。通常更新・学習イベント・再生leaseの旧世代拒否は維持する。受領記録の保持期間と期限切れ判定の実装詳細は個別DEV開始時に決定する。
- readはカーソルpagination（初期20件、上限100件）。時刻ISO 8601 UTC、duration/position整数ms。日付JST YYYY-MM-DD。成功結果にserver_nowとschema_version。エラーは安全なcode、message、retryable、request_id。内部SQLや秘密を返さない。
- 401 SESSION_REQUIRED、403 FORBIDDEN、404 NOT_AVAILABLE（未公開/他人の情報の存在を区別しない）、409 VERSION_CONFLICT / LEASE_LOST / RESTORE_CONFLICT、422 INVALID_INPUT、429 LIMIT_REACHED、503 TEMPORARY_UNAVAILABLE。Supabase RPCの実HTTPステータスとの対応は実装で変換。生成停止はUIの業務状態として返し、既存読取を拒否しない。

## 2. 読取・認証API
| 論理操作 | 入力 | 出力・権限 |
|---|---|---|
| sign_in / sign_out | メール・パスワード / 現セッション | Supabase Auth SDK。登録禁止、初回認証・失効時再認証 |
| get_home | なし | 今日の公開話、未完了最古話、更新対象、予約、次回予定、候補、運用状態。公開済みだけ |
| list_stories | language, level, genre?, cursor? | 候補/公開済作品のメタデータ、公開数、学習済数、次カーソル |
| get_story | story_id | あらすじ・表紙ID・公開済み話一覧、未公開は話番号と公開状態のみ（タイトル等を漏らさない） |
| get_episode | episode_id | 公開済revision、duration_ms、transcript_asset_id、audio_asset_id、再生位置 |
| get_asset_url | asset_id | 署名URLとexpires_at。公開・所有者・候補表紙・発音参照のチェックをStorage RLSまたは限定署名handlerで実行。初期TTL15分案 |
| list_bookmarks | cursor? | 語彙要約・文脈・出典・保存時刻・version、発音asset ID |
| get_learning | from_day, to_day | 日次学習、合計時間、累計完了数、連続日数 |
| get_settings | なし | 言語、レベル、再生速度、字幕設定、settings version、serial version、restore epoch、同期状態 |
| get_operations | なし | generating/waiting/ready/blocked_budget/blocked_capacity/degraded等、次回予定、月間概算（安全な集約のみ） |

署名URL方式はStorage SDKのcreateSignedUrlをRLS下で利用する案を優先。DB RPCのみで署名URL生成できると仮定しない。必要な場合のみEdge Functionを別途検討・承認。URL更新・RangeはPOC対象。URLや原稿の任意パス指定を許可しない。

## 3. 更新API
| 操作 | 入力（共通項目省略） | 動作/結果 |
|---|---|---|
| set_level | language, level, 選択したstory_id（nullは同レベルのおすすめ）, expected_queued_story_id（予約なしはnull）, confirm_queue_clear, expected_serial_version, expected_settings_version、共通更新入力 | ロック後に予約IDと両versionを照合。不一致は競合として無変更、異レベル予約は明示確認時のみ解除。設定・連載・締切前の将来枠を一括更新し、適用日、最新設定・予約・両version、候補/生成待ち状態を返す |
| activate_story | story_id, expected_serial_version | 同レベルの未完結作品を更新対象に、公開済み保持。再生とは独立 |
| queue_story / clear_queue | story_id / なし, expected_serial_version | 同レベルの候補1件予約・解除、変更締切前の次作品枠を再計画 |
| update_settings | 許可フィールド, expected_version | 再生速度/字幕等のみ。任意JSONで権限・レベル等を変更不可 |
| start_playback | episode_id, device_id | 新epochのlease、期限、再生位置とrevision。公開済みのみ |
| checkpoint | epoch, seq, device_id, episode_id, revision_id, position_ms, events[] | 同一lease内の位置更新・イベント追加・期限更新。原子的、古いseqは位置を上書きしない |
| end_playback | epoch, device_id, final_checkpoint? | 最終同期してlease解放、古いepochは新leaseに影響しない |
| set_bookmark | revision_id, vocab_id, saved:boolean, expected_version | 公開済み語彙だけ保存/解除、tombstoneとversion、重複防止 |
| export_learning | なし | version付きJSON、認証情報と署名URLなし |
| validate_restore | backup JSON | 型・サイズ・参照・互換性検証、差分プレビューと一時確認ID（内容hash・現version紐付け） |
| restore_learning | backup, confirmation_id、共通更新入力 | 明示承認後に再検証・原子的置換、旧epoch無効化。バックアップの連載設定は現在の公開履歴を巻き戻さない。締切済み枠も保持。現状バックアップ取得後に実行し、確認IDの対象内容・現状態が変われば再確認。成功済みの再送は共通規則の復元例外に従う |

作品・レベル・予約変更とworkerの予定登録はarchitecture.mdの共通締切判定を使う。各変更結果には適用日を含める。set_levelでは選択作品の言語・レベル・選択可否を検証し、不正な入力は無変更で返す。

checkpoint例: episode/revision UUID、device UUID、epoch 12、seq 4、position_ms 32000、events=[{event_id, seq, media_start_ms:22000, media_end_ms:32000, played_ms:10000, started_at, ended_at}]。各イベントのseqはepoch内で一意、checkpoint seqは位置更新用。イベントは再送で二重集計しない。上限候補は1イベント15秒、1リクエスト20件。10秒間隔を基本にJST日付で分割。シークで飛ばした区間を送らない。lease喪失後の未受理イベントは計上せず明示。受理済みイベントIDに対する再送は同一結果。

## 4. worker限定API（ブラウザ権限なし）
| 操作 | 契約 |
|---|---|
| claim_job | dedupe_key / lease / fencing token を取得。並行workerの重複を防止 |
| reserve_usage | request_id、provider、上限units、最大見積、price_version、期間。台帳lockで予約、未承認課金は拒否 |
| finalize_usage | request_id、実績・状態・課金確認。unknownは残す、二重精算禁止 |
| commit_step | job ID / fencing token / stage / hash / asset参照。古いworker不可 |
| mark_revision_ready | 完全なasset検査・QA合格・時刻整合・権利情報の条件を満たす場合だけ確定 |
| schedule_release | user / serial version / episode / revision / release_day。対象日の05:55 JSTより前に登録し06:00 JSTに公開、前話公開/予定の連続性、1日1枠、予約ルール、ready検証 |
| reconcile_releases | 到達済み枠を確定、次作品を同期、失敗/欠落表示。公開済みは変更しない |
| set_operations_status | sanitized status / reason_codeのみ |

workerはDBの非公開関数に限定した実行権限を優先。service roleが必要なら秘密隔離・最小権限を検証。GitHub Actionsのブラウザからのdispatch API公開は禁止。新レベル要求はDB queueから取得。外部providerの呼出契約はadapter内に閉じ込める。

## 5. フロント内部インターフェース
Player: load(episode/revision/audio), play, pause, seek(ms), setRate, repeat(sentenceRange), subscribe(snapshot)。snapshot=episodeId, revisionId, currentMs, durationMs, rate, status, error。Transcriptはsnapshot購読と教材JSONで位置を計算、独自の再生タイマーを持たない。VocabularyはtokenId→vocabId→entry、別音声の制御をPlayerへ委譲。LearningはPlayerの実再生区間イベントをSyncに渡す。Syncはidempotent queue、lease、versionを管理。UIにDBのservice key・内部モデルを露出しない。

## 6. 検証
API契約はJSON Schema/TS型/Python検証を共有する方針。具体的なライブラリ、migration、endpointの実装は後続。拒否・競合・再送・期限・未公開・予算停止はtesting.mdに従う。未実装・未検証。
