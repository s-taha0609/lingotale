# Phase 7 追加パッケージの導入（Mac）
既存リポジトリを置き換えない。ZIPは新規ファイルのみ、AGENTS.md/PROJECT_STATUS.md/正本/Skillsを上書きしない。以前のZIPを展開し直す必要はない。
1. `cd ~/Developer/lingotale` → `git status --short --branch` で差分がないことを確認。既存差分があれば停止。
2. `unzip -l ~/Downloads/lingotale-phase7.zip` で内容確認。
3. `unzip -n ~/Downloads/lingotale-phase7.zip -d .` で追加。ファイル名が異なる場合調整。既存ファイルがスキップされた場合は内容を比較して停止。`IMPORT.md` は導入説明で、不要ならコミット対象外。
4. `git status --short` と `find tasks/phase7 -name '*.md' | sort` で追加確認。
5. `codex --sandbox read-only --ask-for-approval never` で新規セッション、`prompts/phase7-readonly.md` の本文を送信。計画を読み取るだけ。旧AGENTS.mdのPhase6文言は意図的に維持しており、本指示は読み取りの範囲を超えない。
6. 報告をChatGPTへ共有。計画・正本の変更差分を本人確認後、別途明示許可して文書だけ編集し、対象ファイルのみstage/commit。pushは本人がPrivateと秘密情報を再確認して実行。実行許可を自動的に追加しない。
