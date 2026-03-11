## 目的

GitHub Copilot / Agent の運用ルールを明確化し、コードレビューと実装の品質を安定させる。

## `.github/copilot-instructions.md` の役割

- リポジトリにおける Copilot の基本指示を定義する
- コードレビュー時の優先度（P0〜P3）や出力フォーマットを統一する
- コード編集で必須の規約（命名、責務分離、必須チェックなど）を要約して保持する
- Agent の役割分担（Planner / Builder / Reviewer）と実行時ルールの本体を保持する

## `.github/agents.md` の役割

- AI向けの補助エントリ（参照先案内）として扱う
- 実体ルールは `.github/copilot-instructions.md` を参照する
- 人間向けの長文運用説明は Wiki 側で管理する

## Wiki参照時の注意点

- GitHub Wiki はメインリポジトリと別管理のため、Copilot / Agent が常に自動参照できるとは限らない
- `@workspace` でも、Wikiがワークスペース内に存在しない場合は参照できないことがある

## 運用方針（重要）

- 正本（single source of truth）は Wiki とする
- ただし、Copilot / Agent の実行品質に直結するルールは `.github/copilot-instructions.md` に要約を転記する
- この二重管理を許容し、差分が出た場合は Wiki を優先して `.github` 側へ同期する

## 更新ルール

1. 共通ルールを変更する場合は、まず Wiki を更新する
2. 変更が Copilot / Agent の挙動に影響する場合は `.github/copilot-instructions.md` に同時反映する
3. PR では「Wiki更新」と「`.github` 更新」が揃っていることを確認する

## 反映対象の目安

以下は `.github/copilot-instructions.md` への転記対象とする。

- レビュー優先度（P0〜P3）と指摘テンプレート
- `page.tsx` と `components/Template.tsx` の責務分離
- 命名規約（PascalCase / kebab-case / server-client suffix）
- `database.types.ts` 手編集禁止
- `npm run lint` / `npm run type-check` / `npm run build` の必須チェック

以下は Wiki のみで管理してよい。

- 背景説明や運用の詳細手順
- 長文の手順書・チーム内連絡フロー
