このページは、Singularity Lab Portal プロジェクトでの **GitHub Copilot の実践的な使い方** をまとめたガイドです。

## 目次

1. [GitHub Copilotの使い方（基本）](#github-copilotの使い方基本)
2. [GitHub Copilotコードレビューの実施方法](#github-copilotコードレビューの実施方法)
3. [設計時の使い方](#設計時の使い方)
4. [コード生成の行い方](#コード生成の行い方)
5. [チーム運用ルール](#チーム運用ルール)
6. [公式ドキュメント](#公式ドキュメント)

## GitHub Copilotの使い方（基本）

### 前提

- プロジェクト共通指示は `./.github/copilot-instructions.md` を参照する
- 設計の正本は Wiki / `docs/`（`specification.md`, `database.md`, `api-specification.md`）を参照する

### 日常的な使い方

- **コード理解**: 既存ファイルの役割、責務分離、データフローを質問する
- **実装補助**: 既存実装を参照しながら最小差分の実装案を生成する
- **修正補助**: エラー内容を渡して原因候補と修正案を比較する
- **レビュー補助**: 変更点を P0/P1 優先でチェックさせる

### 依頼テンプレート（例）

```text
対象: app/(authenticated)/documents/page.tsx
目的: フィルタ条件を追加
制約: page.tsxはデータ取得のみ、表示はcomponents/Template.tsxに分離
確認: lint / type-check / format:check / build が通ること
```

## GitHub Copilotコードレビューの実施方法

### レビュー観点（必須）

- P0: セキュリティ・認可・機密漏洩・データ破壊リスク
- P1: 仕様逸脱・重大バグ・運用停止リスク
- P2: 保守性・性能・可読性への中程度影響
- P3: 任意の改善提案（ノンブロッカー）

### 実施フロー

1. PR本文に「目的・非対象・変更範囲」を明記する
2. Copilotレビュー結果を確認する（P0/P1を最優先）
3. 指摘を `Issue / Impact / Suggested Fix` で整理する
4. 修正後に `npm run lint` → `npm run type-check` → `npm run format:check` → `npm run build` を実行する
5. 人手レビューで最終判断する

`npm run format:check` で整形差分が検出された場合は、`npm run format` を実行して整形を適用し、整形差分を含めてコミットする。

### レビュー依頼コメント例

```text
重点確認: 設計書整合性（docs/specification.md, docs/database.md, docs/api-specification.md）
重点確認: 既存実装パターン（責務分離、命名、データアクセス層）
```

## 設計時の使い方

### 使いどころ

- 要件を実装単位に分解する
- 変更対象ファイルと影響範囲を洗い出す
- 既存の設計パターンに合わせた実装方針を決める

### 推奨手順

1. 仕様書の対象章を明確にする（機能仕様・DB設計・API仕様）
2. Copilotに「受け入れ条件」と「非対象」を先に渡す
3. 既存コードの参照元（類似機能）を指定する
4. 実装前に「最小差分か」「責務分離が守られているか」を確認する

### 設計プロンプト例

```text
Issue目的: カレンダー一覧にフィルタを追加
受け入れ条件: 既存UI構成維持、Server Component前提、Template分離維持
非対象: API仕様変更、DBマイグレーション
参照実装: app/(authenticated)/documents
```

## コード生成の行い方

### 基本方針

- 1依頼1目的で小さく進める
- 既存パターンの踏襲を優先する
- 無関係なリファクタリングを混ぜない

### 生成時チェックリスト

- 命名規約（`PascalCase.tsx` / `kebab-case.ts(x)`）を満たす
- `page.tsx` は取得中心、表示は `components/Template.tsx`
- Supabase型 `app/types/lib/database.types.ts` を手動編集していない
- データアクセス層（`app/services/api`）経由で実装している
- `console.log` / `console.info` / `debugger` が残っていない

### 生成プロンプト例

```text
documentsの実装パターンを参考に、applications一覧へ検索条件を追加してください。
変更範囲はapp/(authenticated)/applications配下に限定。
UI変更は最小限。最後にlint/type-check/format:check/build結果を報告してください。
```

## チーム運用ルール

- 正本（single source of truth）は Wiki とする
- ただし、Copilot実行に必須な最小ルールは `./.github/copilot-instructions.md` に要約転記する
- ルール変更時は Wiki を先に更新し、必要なら同PRで `.github/copilot-instructions.md` も同期する
- PRでは「設計整合性」「既存実装パターン整合性」を必ず確認する

## 公式ドキュメント

- Custom Instructions
  - https://docs.github.com/en/copilot/customizing-copilot/adding-repository-custom-instructions-for-github-copilot
- Copilot Code Review
  - https://docs.github.com/en/copilot/using-github-copilot/code-review/using-copilot-code-review
- Copilot Coding Agent
  - https://docs.github.com/en/copilot/using-github-copilot/coding-agent/about-copilot-coding-agent
