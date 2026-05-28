# claude-pr-toolkit

PR作成からGeminiレビュー対応ループまでを自動化する [Claude Code](https://claude.com/claude-code) プラグイン。

## 含まれるもの

### スラッシュコマンド
- **`/create-pr`** — セルフレビュー → PR作成 → CI完了待機 → Geminiレビュー対応ループまでを一気通貫で実行
- **`/review-loop <PR番号>`** — Geminiレビュー対応の1イテレーション。`/loop` と組み合わせて反復実行する

### サブエージェント
- **`pr-precheck`** — `origin/main` との差分を機能/セキュリティ/パフォーマンス観点でレビューし、明確な問題は自動修正してコミット
- **`pr-creator`** — `.github/pull_request_template.md` に準拠した（無ければ標準フォーマットの）PRを作成
- **`pr-reviewer`** — 未解決の Gemini レビュースレッドを取得し、actionable は修正/commit/push、non-actionable は理由返信して resolve

### 全体フロー

```
/create-pr
  ├─ pr-precheck   (セルフレビュー → 自動修正コミット)
  ├─ pr-creator    (PR作成 → push)
  ├─ CI完了待機    (最大10分)
  └─ /loop /review-loop <PR番号>
       └─ pr-reviewer  (Geminiコメント対応・最大3周)
```

## インストール

### 方法1: GitHub からインストール

このリポジトリを GitHub に push 後:

```
/plugin marketplace add <owner>/<repo>
/plugin install claude-pr-toolkit
```

### 方法2: ローカルパスからインストール（開発/お試し用）

```
/plugin marketplace add file:///Users/<your-name>/Documents/claude-plugins/claude-pr-toolkit
/plugin install claude-pr-toolkit
```

## 前提条件

- [GitHub CLI (`gh`)](https://cli.github.com/) がインストールされ、認証済みであること
- リポジトリに [Gemini Code Assist](https://developers.google.com/gemini-code-assist) が連携されていること（`/review-loop` 利用時のみ）
- `jq` がインストールされていること（`/review-loop` の GraphQL レスポンス処理に使用）

## 設定

### 特定の Organization に限定する

組織のリポジトリ以外で誤って動作させたくない場合は、環境変数で許可組織を指定します。

```bash
export CLAUDE_PR_TOOLKIT_ALLOWED_ORG="your-org-name"
```

未設定の場合は、どの owner のリポジトリでも動作します。

### `.github/pull_request_template.md` について

PR本文のテンプレートをカスタマイズしたい場合は、対象リポジトリに `.github/pull_request_template.md` を配置してください。`pr-creator` はテンプレのセクション構造を厳密に維持して本文を組み立てます。

テンプレートが無い場合は標準フォーマット（`## Summary` / `## Test plan`）でPRを作成します。

## 使い方

### 基本

```
/create-pr
```

引数:
- `no-precheck` — PR作成前のセルフレビューをスキップ
- `no-loop` — PR作成後の Gemini レビュー対応ループを起動しない

例:
```
/create-pr no-precheck
/create-pr no-loop
/create-pr no-precheck no-loop
```

### Geminiレビュー対応ループのみを単独起動

```
/loop /review-loop 123
```

## 制限事項

- レビューループは **最大3周** で打ち切ります（無限ループ防止）
- CI完了待ちのタイムアウトは **10分** です
- Gemini レビュー待ちのタイムアウトは **10分** です（経過後はスレッド再確認に進みます）
- 対象は `gemini-code-assist` または `gemini-code-assist[bot]` のコメントのみです（人間や他のBotのレビューには触れません）

## ライセンス

MIT
