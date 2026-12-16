# データベース・ファイル設計書
- DB v0.1 / Phase 5設計承認済み（2026-12-16） / 2026-12-16。SQL migrationではない。architecture.md、requirements.mdを参照。

## 1. モデルと制約
PostgreSQL。IDはUUID（自然キーの一意制約も併用）、時刻timestamptz、音声位置は整数ms、費用は整数micro-JPY、言語BCP47、CEFR enum/check A1〜C2、学習日date (JST)。初期 language=de-DE、translation=ja。FK・CHECK・一意制約をDBで担保。ユーザー関連FKはauth.users。初期の所有者許可は別テーブルで管理。公開用データを限定し、生成途中の内容はprivate schema。以下は論理モデルで、実際のSQLはPhase 6以降。

| テーブル | 主キー・主な列 | 制約・用途 |
|---|---|---|
| allowed_users | user_id PK, enabled | 管理者のみ書込。アクセス許可 |
| user_settings | user_id PK, selected_language, level, playback_rate, transcript_mode, version, restore_epoch, updated_at | 0.5〜2.0、CAS更新 |
| stories | id, language, level, genre, title, summary, cover_asset_id, episode_count, catalog_status | 作品候補の公開可能なメタデータのみ。episode_count>0、通常10。内容本体はprivate |
| story_plans (private) | story_id PK, version, outline_json, characters_json, prompt_version | 結末・話者・全話構成、非公開 |
| episodes | id, story_id FK, number, title | unique(story_id,number), number<=episode_countを検証。未公開タイトルは直接取得不可 |
| episode_revisions (private) | id, episode_id FK, version, state, duration_ms, audio_asset_id, transcript_asset_id, qa_report, hash, created_at | unique(episode_id,version), ready条件は全asset検証済み。公開後は不変 |
| assets (private) | id, kind, object_key, mime_type, bytes, sha256, state, created_at | object_key unique、state=staged/verified/quarantined。削除保護 |
| pronunciation_assets | id, language, pronunciation_key, voice_config_version, asset_id | unique(language,pronunciation_key,voice_config_version)。公開済みtoken参照を検証 |
| episode_pronunciations (private) | revision_id, pronunciation_id | PK両ID。署名許可の関連表 |
| serial_state | user_id PK, active_story_id, queued_story_id, version, updated_at | 1 active, 1 queue。同レベル制約。変更はRPC |
| release_slots (private) | id, user_id, episode_id, revision_id, release_day, publish_at, state, plan_version | state=scheduled/cancelled/confirmed。05:55 JST以降は当日枠を固定。公開済は有効枠・readyなrevision・DB実時計の06:00到達で導出。user/dayとuser/episodeの非cancelled部分一意。revisionはepisodeに一致。公開時刻は6時JST。変更不可ルールはRPC |
| catalog_requests (private) | id, user_id, language, level, status, requested_at | 未完了の同一要求は1件。worker専用 |
| playback_lease | user_id PK, device_id, epoch, expires_at | 新規開始でepoch増加、期限後は旧書込を拒否 |
| playback_positions | user_id, episode_id, revision_id, position_ms, updated_at, version, epoch, seq | PK(user_id,episode_id)。位置<=duration、seqはepoch内単調増加 |
| listening_events | event_id PK, user_id, device_id, epoch, seq, episode_id, revision_id, media_start_ms, media_end_ms, played_ms, started_at, ended_at, learning_day | unique(user_id,epoch,seq)。分割イベントは別seq。lease・時刻・範囲・最大送信区間を検証 |
| bookmarks | user_id, revision_id, vocab_id, saved_at, removed_at, version | PK(user_id,revision_id,vocab_id)。論理削除・CAS。分離動詞のtoken群は同じvocab_id。異なる文脈は別保存可能 |
| daily_learning (derived) | user_id, learning_day, listening_ms, completed_count, qualified | PK(user_id,learning_day)。eventsから再集計可能 |
| episode_learning (derived) | user_id, episode_id, covered_ms, completed_at | PK(user_id,episode_id)。revisionごとの区間和集合を評価、異revisionの位置を混ぜない |
| generation_jobs (private) | id, dedupe_key, story_id, episode_id, revision_id, stage, state, attempts, lease_until, fencing_token, last_error | dedupe_key unique、段階単位の完了記録。状態queued/running/ready/failed/blocked |
| generation_steps (private) | job_id, stage, attempt, result_hash, result_asset_id, status | PK(job_id,stage,attempt)、外部呼出と費用を紐付け |
| budget_months (private) | month_key, reserved_micro_jpy, settled_micro_jpy, unknown_micro_jpy, limits_json, price_version, state | 月単位の行ロック、provider期間も別記録 |
| usage_ledger (private) | id, request_id unique, job_id, provider, model, units, max_cost, actual_cost, state, billing_period, price_version | reserved/settled/unknown/released。予約と確定を二重計上しない |
| mutation_receipts (private) | user_id, request_id, restore_epoch, operation, payload_hash, result, created_at | PK(user_id,request_id)。同じID異payloadは拒否、復元epochで旧書込防止 |
| operations_status | user_id PK, state, reason_code, updated_at, next_expected_at | 原稿、秘密、内部費用情報を含まない安全な状態 |

## 2. 関係とインデックス
- stories 1:N episodes 1:N episode_revisions、revision→audio/transcript assets、pronunciation link N:M。release_slotはuserとepisode/revisionを結ぶ。revisionが同じepisodeに属すことを複合FKで保証。公開済revisionの変更/削除は禁止。公開判定はrelease_slotsの有効枠・ready・時刻到達（一覧、本文、署名URL共通）。
- auth user 1:1 settings/serial/lease、1:N release/positions/events/bookmarks。日次と話別集計はイベントから生成。学習履歴の復元で完了数だけを入力として信用しない。
- index候補: stories(language,level,catalog_status)、release_slots(user_id,publish_at) where state<>cancelled、episodes(story_id,number)、events(user_id,learning_day)、events(user_id,episode_id,revision_id)、bookmarks(user_id,saved_at) where removed_at is null、jobs(state,lease_until)。RLSの結合キーもindex。実行計画は検証後。
- 連載変更/予約/公開計画登録はserial_state行ロック→該当枠ロックの順序。予算処理はbudget_months行→ledger行。外部APIはtransaction外。競合時はversion mismatchで再読込。過去の予定の確定は変更前に行う。公開の判定自体はconfirmedへの更新不要。

## 3. 教材JSON契約（例、実教材ではない）
```json
{
  "schema_version": 1,
  "revision_id": "example-revision",
  "language": "de-DE",
  "translation_language": "ja",
  "level": "A1",
  "duration_ms": 2400,
  "speakers": [{"id":"narrator","label":"ナレーター"}],
  "sentences": [{"id":"s1","speaker_id":"narrator","text":"Anna wartet am Bahnhof.","ja":"アンナは駅で待っています。","start_ms":0,"end_ms":2400,"tokens":[{"id":"t1","text":"Anna","start_ms":0,"end_ms":500,"vocab_id":"v1"},{"id":"t2","text":"wartet","start_ms":500,"end_ms":1100,"vocab_id":"v2"},{"id":"t3","text":"am","start_ms":1100,"end_ms":1450,"vocab_id":"v3"},{"id":"t4","text":"Bahnhof","start_ms":1450,"end_ms":2250,"vocab_id":"v4"}]}],
  "vocabulary": [{"id":"v1","lemma":"Anna","pos":"proper_noun","gender":null,"ja":"アンナ","note":null,"token_ids":["t1"],"pronunciation_id":"p1"},{"id":"v2","lemma":"warten","pos":"verb","gender":null,"ja":"待つ","note":null,"token_ids":["t2"],"pronunciation_id":"p2"},{"id":"v3","lemma":"an dem","pos":"contraction","gender":null,"ja":"〜で","note":null,"token_ids":["t3"],"pronunciation_id":"p3"},{"id":"v4","lemma":"Bahnhof","pos":"noun","gender":"m","article":"der","ja":"駅、鉄道駅","note":null,"token_ids":["t4"],"pronunciation_id":"p4"}],
  "full_translation_ja":"アンナは駅で待っています。"
}
```
例は説明用の短い1文・仮時刻・仮ID。実際のUUIDを要求するDB契約とは別のJSON内部ID。文章内の字位置(start_char,end_char、Unicode code point基準)と空白・句読点を保持して原文を復元できることを正式schemaで要求（例では省略）。各tokenは一意ID、語彙参照必須、0<=start<end<=duration、順序・非重複、文内範囲、話者参照、全ての発音IDが実assetに対応。句読点は原文の文字として保持し単独発音しない。分離動詞は複数tokenが同一vocab_idに参照。名詞以外gender=null、ドイツ語の名詞gender/article必須（複数形のみ等は理由明示）。日本語全文訳は文訳を順に結合する方針。実際のJSON Schemaは後続で実装しPython/TSで共有。公開JSONにはストレージパス・内部prompt・未公開話を含めない。

## 4. Storage設計
private bucket `content`。不変キー `de-DE/stories/{story_id}/cover/{asset_id}.webp`、`de-DE/episodes/{episode_id}/{revision_id}/audio.mp3`、`.../transcript.json`、`de-DE/pronunciation/{asset_id}.mp3`。未公開原稿・QAは別private bucket/schema。ユーザー向けバックアップはユーザーが明示ダウンロード、秘密を含めない。DBにはobject keyとhash、URLは保存しない。画像約250KB/枚、音声64〜96kbps mono候補（品質検証で決定）。DBはメタデータ中心、語彙詳細JSONはStorageに置き、bookmarkはrevisionとvocab IDを保持。bookmark一覧取得は該当公開JSONをキャッシュまたは限定的な語彙要約を保存する設計を選択（初期案: 検証済み語彙要約をDB側に保持する索引を追加して一覧通信量を抑える。JSONが正本、書込はworkerのみ）。

## 5. 権限・競合
- anonはアプリ静的シェル以外のデータアクセス不可。認証済でもallowed_usersにないユーザーは拒否。公開作品候補のメタデータは閲覧可、未公開episode/assetは不可。自分のsettings/positions/bookmarks/eventsだけ読める。書込は検証付きRPCのみ。budget/job/plan/raw assetsはブラウザ直接参照・変更不可。Storage SELECT policyは対応する公開枠または許可された表紙・発音を照合。署名URL発行は同一policyを適用、期限内再利用に注意。
- 競合時、settings/serial/bookmarkはversion CAS、最新状態を再表示して操作をやり直す。削除はtombstoneで古い再送による復活を防ぐ。再生位置はlease epoch+seqで判定、単純な端末時計の後勝ちにしない。イベントはidempotent、受理済み重複は同じ結果を返す。日付境界と倍速・シークはarchitecture.md参照。バックアップ復元ではepoch更新、古いversionに戻さない。古いclientの未送信イベントも拒否し明示する。
- RLS/GRANT/関数のテストとmigration手順はtesting.md。DB実装、SQL実行、実データ投入は未実施。

復元は同一ユーザーの更新を直列化し、プレビュー後の対象データ変更を検出したら再確認を求める。成功時にrestore_epochを進め、再生leaseを失効させる。公開履歴・締切済み枠・冪等受領記録を保持する。同一ユーザーのロック下で成功記録の照会から書き込みまで直列化する。認証・所有権確認を最初に行う。復元要求のみ、現restore_epochの検証前に同一利用者・同一request_id・同一要求内容の成功受領記録を照会する。一致すれば保存済み成功結果を返し、後続の復元があっても現在の状態は変更しない。同一IDで異なる内容は拒否する。他利用者の記録は取得できない。記録がなければ通常のrestore_epoch・確認・有効期限を検証し、期限切れ要求を新規実行しない。復元と成功受領記録は同一トランザクションで保存する。過去の成功結果を受け取ったクライアントは最新状態を再取得し、返却された過去状態を適用しない。通常更新・学習イベント・再生leaseの旧世代拒否は維持する。受領記録の保持期間と期限切れ判定の実装詳細は個別DEV開始時に決定する。
