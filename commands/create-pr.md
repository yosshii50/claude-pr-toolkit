---
description: PRを作成し、Geminiレビュー対応ループを自動起動するコマンド（pr-precheck → pr-creator のサブエージェント連携）
argument-hint: [no-loop] [no-precheck]
allowed-tools: [Bash, Agent, Skill]
---

PR作成コマンドです。引数は「$ARGUMENTS」です。
- `no-loop`: レビューループを起動しない
- `no-precheck`: PR作成前のセルフレビュー（pr-precheck）をスキップする

## ステップ0: 前提チェック（最優先・短絡）

```bash
OWNER=$(git remote get-url origin 2>/dev/null | sed -E 's#.*[:/]([^/]+)/[^/]+(\.git)?$#\1#')
ALLOWED_ORG="${CLAUDE_PR_TOOLKIT_ALLOWED_ORG:-}"
echo "OWNER=$OWNER ALLOWED_ORG=$ALLOWED_ORG"
```

- `OWNER` が空: `❌ git リポジトリでないか、origin リモートが設定されていません。` と表示して **終了**
- `ALLOWED_ORG` が空でなく `OWNER` と一致しない: `❌ このリポジトリの owner は {OWNER} ですが、CLAUDE_PR_TOOLKIT_ALLOWED_ORG={ALLOWED_ORG} に制限されています。` と表示して **終了**
- `ALLOWED_ORG` が空の場合は制限なしで続行

サブエージェント起動コストを避けるため、ガードは必ずオーケストレータ側で短絡させる。

## ステップ1: pr-precheck サブエージェントの起動（セルフレビュー）

引数に `no-precheck` が含まれる場合はこのステップを **スキップ** してステップ2へ。

そうでなければ `Agent` ツールを `subagent_type: "pr-precheck"` で呼び出す。プロンプト:

```
このリポジトリの現ブランチに対して、origin/main との差分を機能面・セキュリティ・パフォーマンスの観点でレビューし、
明確に修正可能な問題は自動修正してコミットしてください（push は不要）。
判断に迷うものは警告として返してください。
最終メッセージに STATUS / FIXED_COUNT / WARNING_COUNT / FIXED_SUMMARY / WARNINGS を含めて返してください。
```

サブエージェントの返却 STATUS をパースして分岐:

### `STATUS: clean`
- 表示: `✅ セルフレビュー: 問題なし`
- ステップ2へ

### `STATUS: fixed`
- 表示:
  ```
  🔧 セルフレビュー: {FIXED_COUNT}件 自動修正しました
  {FIXED_SUMMARY}
  ```
- ステップ2へ

### `STATUS: warnings`
- 表示:
  ```
  ⚠️  セルフレビュー: 修正 {FIXED_COUNT}件 / 自動修正不可の警告 {WARNING_COUNT}件
  ```
- `FIXED_SUMMARY` がある場合は続けて表示
- `WARNINGS` を箇条書きで表示
- 末尾に `これらの警告は手動確認を推奨します。PR作成は続行します。` を表示
- ステップ2へ（**中断しない**）

### `STATUS: error`
- 表示: `❌ pr-precheck がエラーで終了: {REASON}` と表示して **終了**（ステップ2に進まない）

### パース失敗
- サブエージェントの末尾を表示し、`❌ pr-precheck の戻り値を解釈できませんでした。` と表示して **終了**

## ステップ2: pr-creator サブエージェントの起動

`Agent` ツールを `subagent_type: "pr-creator"` で呼び出す。
プロンプトには以下を含める:

```
このリポジトリで main ベースのPRを作成してください。
.github/pull_request_template.md がある場合はそのセクション構造を厳密に維持し、
プレースホルダ文言は実内容に置き換えること。テンプレートが無い場合は標準的なPR本文（## Summary / ## Test plan）で作成すること。
完了したら STATUS / PR_NUMBER / PR_URL を最終メッセージに含めて返してください。
```

## ステップ3: pr-creator の返却をパース

最終メッセージから以下のいずれかを読み取る:

- `STATUS: success` + `PR_NUMBER:` + `PR_URL:` + `TITLE:` → ステップ4へ
- `STATUS: error` + `REASON:` → 理由を表示して **終了**

パースに失敗した場合: サブエージェントの末尾を表示し、`❌ pr-creator の戻り値を解釈できませんでした。` と表示して **終了**。

## ステップ4: 結果表示とCI完了待ち

成功時:
```
✅ PR #{PR_NUMBER} を作成しました
   {PR_URL}
   タイトル: {TITLE}
```

続けて CI 完了を **最大10分** 待機する。

### CI ポーリング

```
⏳ CI 完了を待機します（最大10分）
```
と表示後、以下を実行:

1. 初回チェック: `gh pr checks {PR_NUMBER}`
2. 出力にチェックが**1件も無い**場合（CI未起動 or CI設定なし）: 30秒待ってリトライ（最大3回）。それでも無ければ警告を表示して**ループ起動ステップへ進む**:
   ```
   ⚠️  CI チェックが見つかりません。スキップして次へ進みます。
   ```
3. チェックがある場合、`gh pr checks {PR_NUMBER}` の終了コードと表示で判定:
   - 終了コード `0` (= 全 success/neutral) → CI 成功、ステップ5へ
   - 終了コード `8` (= まだ pending あり) → 30秒待って再実行（最大経過時間 600秒）
   - 終了コード `1` (= 失敗あり) → CI 失敗、下記「CI 失敗時」へ
4. 600秒を超えても pending が残る場合:
   ```
   ⚠️  CI がタイムアウト（10分経過しても完了せず）。手動確認が必要です。
      {PR_URL}/checks
   ```
   と表示し、**レビューループは起動せず終了**

### CI 成功時

```
✅ CI 完了（全チェック成功）
```
と表示してステップ5へ。

### CI 失敗時

失敗したチェックを抽出して表示:

```bash
gh pr checks {PR_NUMBER} 2>&1 | grep -E "(fail|FAIL)"
```

```
❌ CI 失敗:
{失敗一覧}
   {PR_URL}/checks

ログ確認: gh run view --log-failed
```
と表示し、**レビューループは起動せず終了**。`no-loop` 指定の有無に関わらず終了する。

## ステップ5: レビューループ起動

引数に応じて分岐:

- `no-loop` が含まれる場合:
  ```
  レビュー対応ループを開始するには: /loop /review-loop {PR_NUMBER}
  ```
  と表示して終了
- それ以外:
  ```
  🔄 Gemini レビュー対応ループを起動します（最大3周）
  ```
  と表示後、`Skill` ツールを `skill: "loop"`, `args: "/review-loop {PR_NUMBER}"` で呼び出す
