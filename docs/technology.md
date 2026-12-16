# 技術選定・費用検証書

- 文書ID: TECH
- バージョン: 0.1
- 更新日: 2026-12-16
- 状態: Phase 4 推奨案・ユーザー条件付き承認済み（2026-12-16）。公式資料による机上調査のみ。API・iPhone実機検証は未実施。
- 正本: `product.md` / `requirements.md` v1.1 / `ui-ux.md` v0.2（Phase 3承認済み）
- 本書は技術構成の提案であり、機能要件の削減、有料契約、本実装を許可しない。

## 1. 判断基準

月額500円以内（既契約ChatGPT/Codexを除く）、自然な標準ドイツ語の複数話者、単語単位同期、iPhoneロック画面・バックグラウンド再生、PC同期、毎朝6時（JST）公開、長期保存を重視する。費用・運用負担・移行性・品質・生成物の利用条件を比較する。将来の一般公開時の費用は別途見積もる。

## 2. 推奨技術スタック（条件付き）

| 領域 | 第一候補 | 理由・条件 |
|---|---|---|
| クライアント | PWA / React / TypeScript / Vite / CSS | 同一コードでiPhone・PC、既承認の深緑白UIを実装。HTML audioとMedia Session APIを実機検証。SSR不要 |
| PWA | Web App Manifest、アイコン、必要最小限のService Worker | ホーム画面起動。認証情報・非公開音声を無条件キャッシュしない。オフライン教材は対象外 |
| ホスティング | Cloudflare Pages Free | 静的配信、HTTPS、標準サブドメイン。独自ドメイン不要 |
| DB・認証 | Supabase Free / PostgreSQL / Auth / RLS | 共通ユーザー、学習進捗、公開状態。登録を制限し既存ユーザーのみ認証、セッション保持、失効時再認証 |
| 音声・表紙保存 | Supabase Storage private bucket | 最初は単純な構成。RLS・署名URL・Range・期限切れ時の復旧を検証。必要時Cloudflare R2 Standardへ移行 |
| 教材生成 | Gemini 3.1 Flash-Lite（Free） | 本文、全話構成、翻訳、語彙情報、レビューを構造化JSONで生成。ドイツ語品質・枠・利用条件は要検証 |
| 音声 | Google Cloud Text-to-Speech Neural2 | ドイツ語のG（女性）・H（男性）、SSML、タイムポイント。三人以上を区別する必要がある場合は他音声・別方式を検証 |
| 同期 | SSML mark / v1beta1 timepoints | 同じ生成レスポンスの音声と時刻を使う。語ごとにmarkを挿入、上限に応じ話者・文単位で分割し、PCMで連結し時刻を加算後MP3化。欠落・数字・略語・複合語・空白・エンコード遅延を測定 |
| 音声処理 | Python / FFmpeg | 音声断片連結、長さ検査、単語音声キャッシュ、時刻の正規化 |
| 表紙 | Cloudflare Workers AI / FLUX.1 schnell | 作品単位で生成、WebP等で圧縮。文字入り画像は避けタイトルをUIで表示。モデル利用条件を確認 |
| 定期生成・品質検証 | GitHub Actions / Linux / Python | Mac常時稼働不要、事前生成、CI。非公開リポジトリ、実行時間と共有枠を管理 |
| テスト | Vitest、Playwright、pytest、実機 | 単体・ブラウザ・生成データの検証。Playwright WebKitはiOS実機の代替ではない |

使用言語は画面側TypeScript、教材制作側Pythonの2系統に限定。ライブラリのバージョンはPoCの採用判断後、DEV-01で互換性を確認して固定する。追加の常時稼働サーバー、Kubernetes、マイクロサービス、独自認証実装、重いUIキットは初期対象外。

## 3. 音声と同期の比較

| 候補 | 公式料金・条件 | 時刻取得 | 判断 |
|---|---|---|---|
| Google Neural2 | 月100万文字まで無料、超過$16/100万文字。請求設定必須 | SSML mark (v1beta1) | 第一候補、品質・2音声の制約を検証 |
| Google Chirp 3 HD | 月100万文字まで無料、超過$30/100万文字 | Neural2と同じ方法が使えるとは仮定しない。別途アラインメントを検証 | 音質比較・代替候補 |
| Amazon Polly Neural | 無料枠終了後$16/100万文字（音声・Speech Marksを別にリクエスト、両方計上） | Speech Marks | 代替。独立したAWS契約・費用が増える |
| Azure Speech Neural | F0月50万文字。HD等対象外。製品条項で事前構築済みニューラル音声の出力使用権は有料層のみに明記 | SDK WordBoundary | 有料層の契約・単価確認後の候補。F0の保存・配信権を推定しない |
| WhisperX等の強制アラインメント | OSS自体は無償でもCPU/GPU実行・モデル利用条件・時間の負担 | 既知の原稿と音声を対応 | Neural2で精度不足の時のみ検討 |

Googleは生成音声をアプリやメディアに利用可能と説明（規約等遵守）。音声候補のサンプルは公式音声一覧で試聴可能。感情・自然さは未評価。単語単位で音声を合成・連結する方式は不自然になりやすいため採用しない。単語単体の発音だけは別ファイルを生成・キャッシュする。話者ごとに声の設定を固定する。

## 4. コンテンツ制作と公開（設計案）

1. 作品の10話の構成・キャラクター・CEFR基準を作る。
2. 選択中作品の2〜3日分の教材を先行生成する（初期案）。AIに全話を一度に音声化させない。
3. 本文、文単位日本語訳、全文訳（文訳から組み立て可）、各トークンの文脈義・原形・品詞・性・熟語、話者IDを構造化する。JSON schemaとレビューで欠落、整合性、難易度を検査する。個人学習データをAIに送信しない。
4. 音声と同期データを生成し、単語発音は原形・発音単位で重複排除する。品質・長さ・時刻・費用の検査に失敗した教材は公開しない。
5. 非公開ストレージに格納し、公開予定をDBに記録する。毎朝6時の閲覧可能性はサーバー側の時刻判定（RLS/RPC等）で決め、ブラウザ時計や6時ちょうどのActions実行に依存させない。未来の音声・原稿も署名URL等の発行を拒否。
6. Actionsは例えば04:17 JST、必要に応じ05:23 JST再確認。更新対象のバージョンと一意制約・トランザクションで二重公開・切替競合を防ぐ。予算停止・生成不足の場合は欠落を表示し既存教材を維持。
7. 作品・レベル・予約変更は5時55分JSTを当日枠の締切とする。定刻ジョブやコミット時刻追跡に依存せず、公開済みA1は即時再生、未準備の話は翌朝6時に再予定する。必要なら安全なサーバー側ジョブ要求を設けるがブラウザに生成キーを渡さない。Actionsの定期実行は遅延・欠落がありSLAはない。

## 5. 費用モデル（税・為替は感応度）

前提: 30日、30話×1.5分=45分、3作品・表紙3枚、1人。本文45,000文字を中心値とし、語彙発音・SSML・再試行を含め総計100,000文字/月を初期上限案とする。Geminiの入力30万・出力30万トークン/月（レビュー・思考を含む仮の枠）、Actions 30回×10分=300分にCI等を加える。実測ではない。無料枠は地域、契約、他のプロジェクト利用量、料金変更に依存。

| 項目 | 無料枠・条件 | 通常想定 |
|---|---|---|
| Gemini 3.1 Flash-Lite | 無料対象、レート上限あり。無料版の入力は製品改善に使われ得る | $0 |
| Google Neural2 | 月100万文字、請求設定必須 | $0 |
| Workers AI | 10,000 neurons/日、Freeでは超過処理エラー | $0 |
| Supabase Free | DB 500MB、ファイル1GB、egress 5GB＋cached 5GB/月、低活動7日で休止の可能性 | $0 |
| Cloudflare Pages | 静的アセット要求無料、ビルド等上限あり | $0 |
| GitHub Actions | GitHub Free非公開等の共有compute $12/月相当（公式2026-12-16確認）、標準Linux $0.006/分換算2000分。その他利用と共有 | $0 |
| ドメイン | 無料のpages.devを利用 | $0 |

無料枠を満たす通常月は追加料金0円見込み。月500円の厳守を保証するものではない。初回契約・支払方法登録・前払残高等が必要な場合は別途承認。

有料感応度（実勢レートでなく1USD=160円または180円、税相当10%を保守的に乗せる。実際の税・為替手数料は請求条件に従う）:
- Gemini 3.1 Flash-Lite有料単価: 入力$0.25/M、出力$1.50/M。30万ずつなら$0.525 = 約92円/104円。無料枠を超えたら自動切替はしない。
- Neural2の無料枠が使えず10万文字が全量課金なら$1.60 = 約282円/317円。Geminiも課金された場合合計$2.125 = 約374円/421円。その他費用ゼロの条件。
- Polly: 本文45,000文字の音声とSpeech Marksを別取得すると$1.44=約253円/285円（単語発音・再生成は別）。追加で発音30,000文字なら$0.48。Geminiも有料なら合計$2.445=約430円/484円。余裕がないため代替は個別承認。
- 無料枠が変わる/失効する場合や追加費用が見込まれる場合は停止・再選定する。

ストレージ: 音声64kbpsなら45分×60×64,000/8=21.6MB/月、30〜60分では14.4〜28.8MB。表紙3枚×250KB=0.75MB。単語音声等込みで月25〜45MBを仮定。1年300〜540MB、2年600〜1080MB。Supabase Storage 1GBの70%に達する前に移行計画、80%で新規生成を止める案。R2 Standard 10GB-month無料、インターネット向けegress無料、操作枠あり。R2への移行は署名・認証・Range・費用を検証後に承認。無期限無料を保証しない。DBは500MBを別計測。バックアップはファイルとDBを別々にMac等へ暗号化して保管し、公開済み作品を自動削除しない。

## 6. 費用制御と安全対策

- 無料プランを維持。支払方法登録や従量課金有効化はユーザー承認後。Google Cloudの請求設定必須と、アラートだけでは支出停止できない点を説明。Spend Capが利用可能かは対象サービス・アカウントで確認（プレビュー、絶対上限を保証しない）。
- アプリ内部の予算台帳: 有料見込み350円で新規生成停止の初期案。税・FX・遅延・同時処理の余裕150円。生成前の最大見積もりを予約・原子的に更新、処理終了後実績照合。通貨換算は保守的、料金表を更新。
- 文字数・トークン・画像数・再試行回数・Actions時間を制限、枠を共有する既存利用を確認。初期案 100,000 TTS文字/月、30万入力・30万出力トークン/月、画像生成12回/月、生成ジョブ1回につき最大1再試行（上限に達したら停止）。31日月・レベル変更も予算台帳に含める。
- GitHubの課金停止予算が利用可能なら設定。外部APIはサーバー側のみ、専用プロジェクト・最小権限。Google Cloud認証はGitHub ActionsのOIDC/Workload Identity Federationを優先。Supabaseサービスロールはブラウザ禁止、RLSで所有者と公開範囲を検証。Cloudflare APIトークンは権限を絞る。
- 予算停止時は課金済みの準備済み教材（追加費用なし）を公開可能とし、既存教材を保持。運用費の固定費・保存費が上限に達する場合は別途協議。無制限再試行・自動有料アップグレードを禁止。

## 7. 提供方式・運用の代替

PWAを第一候補とし、HTMLAudioElementをアプリ全体で1つ維持、Media Session APIで対応アクションを登録。再生位置はaudio.currentTimeから求める。OS制約を回避する目的でWeb Audioに依存しない。画面ロック、イヤホン、Safari・ホーム画面版、速度0.5〜2倍、バックグラウンド後の復帰、署名URLの期限・シークを確認。ネイティブアプリの通常配信にはApple Developer Program年99USD（月換算1,320〜1,485円、税別、160〜180円/USD）で予算超過。無料Personal Teamは期限付きで継続利用に不適。PWAが要件を満たさなければ独断で要件緩和せず再選定する。

Supabaseを選ぶ理由はAuth・DB・Storageをまとめて利用できること。無料枠低活動休止があるため自然な日々の実利用と運用ジョブを確認、休止時の復旧手順を作る。無目的なkeepaliveは採用しない。Cloudflare D1＋R2＋独自認証は容量の利点があるが初期工数を増やすため不採用。専用VPS等は固定費と保守負担から不採用。

## 8. 実装前の技術検証ゲート（未実施）

| ID | 対象 | 合格基準案・方法 |
|---|---|---|
| POC-01 | 音声品質 | 1〜2分のA1・B2サンプルにナレーターと登場人物の声を区別できること。標準発音・感情・自然さ・速度をユーザー試聴。必要に応じ3話者も検証 |
| POC-02 | 字幕同期 | 各サンプルから合計50語以上を抽出、手動で波形・聞き取り時刻と比較。95%以上が±200ms以内、全語に有効な順序付き時刻。数詞・分離動詞・句読点・連結境界・シーク・速度変更も検証（閾値は案） |
| POC-03 | iPhone | Safariとホーム画面追加版で各2分のロック再生、イヤホン操作、他アプリ切替、速度・シーク、復帰を実機確認 |
| POC-04 | 教材 | A1とB2の原稿・翻訳・文脈義・名詞の性・分離動詞を人間確認。公開前に欠落データを検知。C1/C2含む基準は後続のcontent-guidelines.mdで整備 |
| POC-05 | 料金 | 少量の実測文字数・トークン・画像・Actions時間・保存量から30/31日月と切替/再試行の上限を算出。予算停止を模擬し、既存再生可能 |
| POC-06 | 認証と同期 | 2端末で同一アカウント、再生位置・単語・履歴の同期、未認証・未公開アクセス拒否、セッション失効・署名URLの更新 |
| POC-07 | 自動公開 | Mac停止状態、事前生成済み教材をJST6時境界で閲覧可能、重複・切替・障害・予算停止時に既存作品維持 |

限定的な検証を行う場合は、別途承認、費用・実行範囲の合意後に実施する。検証コードは本実装と分ける。現時点では全件未実施。Phase 5は上記を前提に条件付きで設計可、重大な不合格なら技術選定へ戻る。

## 9. 公式参照資料（2026-12-16確認）

- Google Cloud TTS pricing: https://cloud.google.com/text-to-speech/pricing?hl=JA
- Google Cloud TTS voices: https://docs.cloud.google.com/text-to-speech/docs/list-voices-and-types
- SSML・timepoints: https://docs.cloud.google.com/text-to-speech/docs/ssml ; https://docs.cloud.google.com/text-to-speech/docs/reference/rest/v1beta1/text/synthesize
- TTS input limits・output use: https://docs.cloud.google.com/text-to-speech/quotas ; https://docs.cloud.google.com/text-to-speech/docs/basics
- TTS billing setup: https://docs.cloud.google.com/text-to-speech/docs/get-started
- Gemini: https://ai.google.dev/gemini-api/docs/pricing
- Microsoft pricing / terms / WordBoundary: https://azure.microsoft.com/ja-jp/pricing/details/speech/ ; https://www.microsoft.com/licensing/terms/product/MicrosoftAzure/all ; https://learn.microsoft.com/en-us/python/api/azure-cognitiveservices-speech/azure.cognitiveservices.speech.speechsynthesiswordboundaryeventargs
- Polly: https://aws.amazon.com/polly/pricing/ ; https://docs.aws.amazon.com/polly/latest/dg/speechmarks.html ; https://aws.amazon.com/polly/faqs/
- Supabase: https://supabase.com/pricing ; https://supabase.com/docs/guides/auth/sessions ; https://supabase.com/docs/guides/storage/buckets/fundamentals ; https://supabase.com/docs/guides/platform/backups ; https://supabase.com/docs/guides/platform/free-project-pausing
- Cloudflare: https://developers.cloudflare.com/pages/functions/pricing/ ; https://developers.cloudflare.com/r2/pricing/ ; https://developers.cloudflare.com/workers-ai/platform/pricing/ ; https://developers.cloudflare.com/workers-ai/models/flux-1-schnell/
- GitHub: https://docs.github.com/en/billing/concepts/product-billing/github-actions ; https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule
- Google Cloud billing: https://docs.cloud.google.com/docs/get-started/learn-about-billing ; https://docs.cloud.google.com/billing/docs/release-notes ; https://docs.cloud.google.com/iam/docs/workload-identity-federation-with-deployment-pipelines
- Apple: https://developer.apple.com/jp/programs/enroll ; https://developer.apple.com/help/account/basics/about-your-developer-account
- Web: https://developer.mozilla.org/en-US/docs/Web/API/MediaSession ; https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement/playbackRate ; https://react.dev/learn ; https://vite.dev/guide/
- WhisperX: https://github.com/m-bain/whisperX

## 10. 承認事項・残課題

承認対象は推奨スタックと費用制御案、技術検証計画。確定した要件・UI（深緑白）を変更しない。料金は公表値からの試算で、アカウント適用枠、請求条件、レート制限、モデルの利用権、音質、字幕精度、PWA実機動作、実行時間は未検証。サービス契約、クラウド作成、API呼び出し、実装、デプロイ、GitHub登録を実施していない。Phase 5の設計は承認済み。POC-05で試算、測定使用量からの換算額、確認済み実請求額を区別し、POC-07で予算停止時の公開を検証する。限定PoCの実施は別途承認を得る。
