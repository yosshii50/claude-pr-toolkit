---
description: GeminiのPRレビュー対応の1イテレーションを pr-reviewer サブエージェントに委譲し、結果に応じて次周回をスケジュールする
argument-hint: <pr-number>
allowed-tools: [Bash, Agent]
---

Gemini レビュー対応ループの1イテレーションです。引数は「$ARGUMENTS」です。
`/loop /review-loop <pr-number>` 経由で動的ペーシング反復実行されることを想定しています。
重い作業は **pr-reviewer サブエージェント** に委譲し、このオーケストレータは反復制御だけ行います。

## ファイル

- カウンタ: `/tmp/review-loop-{PR番号}.count` — 現在の反復回数
- フェーズ: `/tmp/review-loop-{PR番号}.phase` — 待機フェーズ（`ci` / `gemini`）
- マーカー: `/tmp/review-loop-{PR番号}.marker` — Gemini新規レビュー検出用カウント

## ステップ0: 前提チェック（短絡）

```bash
OWNER=$(git remote get-url origin 2>/dev/null | sed -E 's#.*[:/]([^/]+)/[^/]+(\.git)?$#\1#')
ALLOWED_ORG="${CLAUDE_PR_TOOLKIT_ALLOWED_ORG:-}"
echo "OWNER=$OWNER ALLOWED_ORG=$ALLOWED_ORG"
```

- `OWNER` が空: `❌ git リポジトリでないか、origin リモートが設定されていません。` と表示して **終了**（ScheduleWakeup を呼ばず /loop も止める）
- `ALLOWED_ORG` が空でなく `OWNER` と一致しない: 以下を表示して **終了**:
  ```
  ❌ このリポジトリの owner は {OWNER} ですが、CLAUDE_PR_TOOLKIT_ALLOWED_ORG={ALLOWED_ORG} に制限されています。
  ```
- `ALLOWED_ORG` が空の場合は制限なしで続行

## ステップ1: 引数検証

`$ARGUMENTS` を空白で分割し第1引数を整数パース。失敗時:
```
❌ PR番号が指定されていません。使い方: /loop /review-loop <pr-number>
```
と表示して **終了**（ScheduleWakeup を呼ばない）。

## ステップ2: フェーズ判定

フェーズファイル `/tmp/review-loop-{PR番号}.phase` の有無で分岐:

- ファイルあり、内容が `ci` → ステップ2-A（CI完了待ち）へ
- ファイルあり、内容が `gemini` → ステップ2-B（Geminiレビュー待ち）へ
- ファイルなし → ステップ3（反復上限チェック）へ

### ステップ2-A: CI完了チェック

```bash
gh pr checks {PR番号}
```

終了コードで判定:

- `0` (全 success/neutral): CI 成功
  1. **反復上限プリチェック**: `/tmp/review-loop-{PR番号}.count` を読み、値が **3以上** なら次イテレーションは必ず上限超過になるため、`/gemini review` を投稿せず終了:
     - `/tmp/review-loop-{PR番号}.count` / `.phase` / `.marker` をすべて削除
     - 以下を表示して **終了**（ScheduleWakeup を呼ばない）:
       ```
       ⛔ 反復上限(3周)に達しました。PR #{PR番号} は手動レビューが必要です。
          （これ以上 /gemini review は投稿しません）
       ```
  2. `gh pr comment {PR番号} --body "/gemini review"` を実行
  3. 投稿前の Gemini レビュー件数を取得してマーカーに保存:
     ```bash
     gh api graphql -f query='
     query($owner: String!, $repo: String!, $pr: Int!) {
       repository(owner: $owner, name: $repo) {
         pullRequest(number: $pr) {
           reviews(last: 100) { nodes { author { login } } }
         }
       }
     }' -f owner=<owner> -f repo=<repo> -F pr={PR番号} \
       | jq '[.data.repository.pullRequest.reviews.nodes[] | select(.author.login | startswith("gemini"))] | length' \
       > /tmp/review-loop-{PR番号}.marker
     ```
  4. フェーズを `gemini` に更新: `echo gemini > /tmp/review-loop-{PR番号}.phase`
  5. 表示:
     ```
     ✅ CI 成功 → /gemini review を投稿、Geminiレビュー待ちへ
     ```
  6. `ScheduleWakeup(delaySeconds: 90, reason: "Geminiレビュー待ち", prompt: "/review-loop {PR番号}")` で **終了**

- `8` (pending あり): CI 進行中
  - 表示: `⏳ CI 実行中 (90秒後に再確認)`
  - `ScheduleWakeup(delaySeconds: 90, reason: "CI完了待ち", prompt: "/review-loop {PR番号}")` で **終了**
  - **フェーズ・カウンタは変更しない**

- `1` (失敗あり): CI 失敗
  - フェーズ・カウンタ・マーカーをすべて削除
  - 失敗チェック一覧を表示:
    ```bash
    gh pr checks {PR番号} 2>&1 | grep -E "(fail|FAIL)"
    ```
    ```
    ❌ CI 失敗 - ループを終了します
    {失敗一覧}
    ```
  - **ScheduleWakeup を呼ばず終了**

### ステップ2-B: Geminiレビュー待ちチェック

現在の Gemini レビュー件数を取得:

```bash
gh api graphql -f query='
query($owner: String!, $repo: String!, $pr: Int!) {
  repository(owner: $owner, name: $repo) {
    pullRequest(number: $pr) {
      reviews(last: 100) { nodes { author { login } } }
    }
  }
}' -f owner=<owner> -f repo=<repo> -F pr={PR番号} \
  | jq '[.data.repository.pullRequest.reviews.nodes[] | select(.author.login | startswith("gemini"))] | length'
```

マーカーの値と比較:

- 現在 > マーカー: 新規 Gemini レビューあり
  - フェーズ・マーカーを削除（カウンタは維持）
  - 表示: `✅ Gemini 新規レビュー検出 → 次イテレーションへ`
  - ステップ3に進む（同じターン内で続行）

- 現在 ≤ マーカー: まだレビューが来ていない
  - 表示: `⏳ Gemini レビュー待機中 (90秒後に再確認)`
  - `ScheduleWakeup(delaySeconds: 90, reason: "Geminiレビュー待ち", prompt: "/review-loop {PR番号}")` で **終了**
  - **フェーズ・カウンタは変更しない**

- 待機開始から **10分以上** 経過している場合（タイムアウト判定はマーカーファイルの mtime と現在時刻の差で行う）:
  - 表示: `⚠️  Gemini レビューがタイムアウト（10分） → スレッド再確認に進みます`
  - フェーズ・マーカーを削除してステップ3へ進む

## ステップ3: 反復上限チェック

カウンタファイル: `/tmp/review-loop-{PR番号}.count`

1. ファイルが無ければ `1` を書き込む（今回が1周目）
2. あれば数値を読んで `+1` して書き戻す
3. 読み込んだ値が **4以上** なら上限超過:
   - `/tmp/review-loop-{PR番号}.count` / `.phase` / `.marker` をすべて削除
   - 以下を表示して **終了**（ScheduleWakeup を呼ばない）:
     ```
     ⛔ 反復上限(3周)に達しました。PR #{PR番号} は手動レビューが必要です。
     ```

## ステップ4: pr-reviewer サブエージェントの起動

`Agent` ツールを `subagent_type: "pr-reviewer"` で呼び出す。プロンプト:

```
PR #{PR番号} に対する Gemini レビュー対応の {iteration}周目を実行してください。
- 未解決の Gemini スレッドのみが対象
- actionable は修正・コミット・push、non-actionable は理由返信
- actionable 対応でコード変更を行った場合、変更後のコードと PR 本文（`gh pr view {PR番号} --json body` で取得）の記載に矛盾がないか必ず確認し、矛盾があれば `gh pr edit {PR番号} --body "..."` で本文を更新してください（.github/pull_request_template.md がある場合はそのセクション構造を維持すること）。本文更新は push 後に実施し、テンプレートのプレースホルダ文言は実内容で置き換えること。
- 全スレッド処理後、STATUS / ITERATION / ACTIONABLE_FIXED / NON_ACTIONABLE_REPLIED / CODE_CHANGED / PR_BODY_UPDATED を最終メッセージに含めて返してください
```

`{iteration}` には今回のカウンタ値を埋める。

## ステップ5: 返却ステータスのパースと次の挙動

サブエージェントの最終メッセージから STATUS をパース:

### `STATUS: done`
- `/tmp/review-loop-{PR番号}.count` / `.phase` / `.marker` をすべて削除
- 以下を表示して **終了**（ScheduleWakeup を呼ばない）:
  ```
  ✅ Gemini レビュー全対応完了 (iteration {N})
     PR #{PR番号}
     対応: 修正 {ACTIONABLE_FIXED}件 / 返信のみ {NON_ACTIONABLE_REPLIED}件
  ```
- `PR_BODY_UPDATED: true` の場合は続けて表示: `📝 PR本文をコード変更に合わせて更新しました`

### `STATUS: continue`
- 進捗を表示:
  ```
  🔄 Iteration {N}/3: 修正 {ACTIONABLE_FIXED}件 / 返信のみ {NON_ACTIONABLE_REPLIED}件
  ```
- `PR_BODY_UPDATED: true` の場合は続けて表示: `📝 PR本文をコード変更に合わせて更新しました`
- 次の挙動:
  - `CODE_CHANGED: true`:
    - フェーズを `ci` に設定: `echo ci > /tmp/review-loop-{PR番号}.phase`
    - 表示: `⏳ CI 完了待ちへ移行`
    - `ScheduleWakeup(delaySeconds: 90, reason: "CI完了待ち", prompt: "/review-loop {PR番号}")`
  - `CODE_CHANGED: false`:
    - フェーズは設定しない
    - `ScheduleWakeup(delaySeconds: 60, reason: "未対応スレッド再確認 (iteration {N+1})", prompt: "/review-loop {PR番号}")`

### `STATUS: error`
- カウンタ・フェーズ・マーカーは削除しない（手動介入の余地を残す）
- 以下を表示して **終了**（ScheduleWakeup を呼ばない）:
  ```
  ❌ pr-reviewer がエラーで終了: {REASON}
     PR #{PR番号} は手動対応が必要です。
  ```

### パース失敗
サブエージェントの末尾を表示し、`❌ pr-reviewer の戻り値を解釈できませんでした。` と表示して **終了**（ScheduleWakeup を呼ばない）。
