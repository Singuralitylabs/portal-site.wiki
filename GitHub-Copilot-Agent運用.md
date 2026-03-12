## 目的

GitHub Copilot / Agent の運用ルールを明確化し、コードレビューと実装の品質を安定させる。

## `.github/copilot-instructions.md` の役割

- リポジトリにおける Copilot の基本指示を定義する
- コードレビュー時の優先度（P0〜P3）や出力フォーマットを統一する
- コード編集で必須の規約（命名、責務分離、必須チェックなど）を要約して保持する
- Agent の役割分担（Planner / Builder / Reviewer）と実行時ルールの本体を保持する

## `agents.md` 廃止方針

- 本リポジトリでは `.github/agents.md` は廃止する
- Agent運用ルールは `.github/copilot-instructions.md` に統合する
- 人間向けの詳細運用説明は Wiki 側で管理する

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

## レビュー最適化（`copilot-instructions.md` 活用）

- レビュー優先度を `P0 → P1 → P2 → P3` で固定し、重大リスクを先に検出する
- 指摘テンプレート（Severity / Issue / Impact / Suggested Fix）を統一し、レビュー品質のばらつきを抑える
- 設計書整合性（`docs/specification.md` / `docs/database.md` / `docs/api-specification.md`）を必須観点にする
- 既存実装パターン（責務分離、命名、データアクセス層）との一致を必須観点にする
- 最終ゲートとして `npm run lint` / `npm run type-check` / `npm run build` を固定運用する

## AIエージェント処理フロー（仕組み）

1. Planner Agent が Issue/PR/設計書から目的・完了条件・非対象を整理する
2. Builder Agent が `copilot-instructions.md` の制約に従い、最小差分で実装する
3. Reviewer Agent が P0〜P3 で指摘を分類し、根拠・影響・修正案を提示する
4. 人手レビューで妥当性を確認し、必要なら再実装する
5. `lint` / `type-check` / `build` 成功を確認してマージ判断する

## 公式ドキュメント準拠のベストプラクティス

以下の公式ドキュメントに基づき、運用を統一する。

- GitHub Copilot Custom Instructions（リポジトリ指示）
	- https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
- GitHub Copilot Code Review（PRレビュー運用）
	- https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review
- GitHub Copilot Coding Agent（エージェント実行）
	- https://docs.github.com/en/copilot/using-github-copilot/coding-agent/about-copilot-coding-agent

運用上の推奨事項:

- 指示は `copilot-instructions.md` に集約し、曖昧な重複を避ける
- Wiki を正本とし、AI実行に必須な最小ルールのみ `.github` に要約転記する
- 「方針」「禁止事項」「レビュー観点」を明文化し、レビュー時の解釈差を減らす
- 不要な設定ファイルは増やさず、運用ルールの実体は `copilot-instructions.md` に一本化する

## チーム開発での運用方法

- 役割分担: 仕様確認（人）/ 実装（Agent）/ 最終判断（人）を明確化する
- PR運用: 変更背景・方針・非対象を本文に明記し、コメントで意思決定ログを残す
- 同期運用: ルール変更時は Wiki を先に更新し、同PRで `.github` 側も同期する
- 品質運用: CI結果とレビュー指摘の両方を満たしてからマージする
- ナレッジ運用: 再発する指摘は Wiki と `copilot-instructions.md` の両方に反映する
