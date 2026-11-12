# ローカルSupabase環境構築

Docker 上に自分専用の Supabase を起動し、ポータルサイトのテーブル・RLS ポリシーを再現する手順（任意）。共有の開発用 Supabase に影響を与えずに、マイグレーションや RLS ポリシーを試したいときに使う。

Google ログインは外部の OAuth 設定に依存するため、ローカルでは実施できない。

## 事前準備（初回のみ）

[Docker Desktop](https://www.docker.com/products/docker-desktop/) をインストールし、起動しておく。

## 手順

コマンドはリポジトリのルートで実行する。Windows と Mac で異なる箇所のみ、bash と PowerShell を併記する。

### Step 1: ローカル Supabase を起動する

```
npx supabase start
```

初回は Docker イメージのダウンロードで数分かかる。この時点ではテーブルは作られていない。

### Step 2: マイグレーションを適用する

```
npm run db:migrate:docker
```

リポジトリの `supabase/migrations/` 配下の SQL を、`scripts/apply-local-migrations.cjs` に定義された順番でローカルの DB コンテナに適用する（クラウドの Supabase には接続しない）。マイグレーションファイルを別途ダウンロードする必要はない。

最後に「55 件のマイグレーションを適用しました。」のように表示されれば成功（件数はマイグレーションの追加に応じて増える）。

> **新しいマイグレーションファイルを追加したとき**
> `scripts/apply-local-migrations.cjs` の `ORDERED_RELATIVE_PATHS` にも、依存関係を満たす位置に追記する。リストと実際のファイルが一致しない場合、スクリプトは何も適用せずに停止する。

### Step 3: Studio でテーブルを確認する

ブラウザで `http://127.0.0.1:54323` を開く。

- **Table Editor**: `applications` / `categories` / `documents` / `position_tags` / `positions` / `users` / `videos` が並んでいれば OK
- **Authentication → Policies**: 各テーブルの RLS ポリシーを確認できる

### Step 4: アプリをローカル Supabase につないで起動する

接続先の値を確認する（使うのは `API_URL` と `PUBLISHABLE_KEY`）。

```
npx supabase status -o env
```

リポジトリのルートに `.env.local` を新規作成し、次の 2 行を書く。すでに `.env.local` がある場合は、Step 5 の削除で失わないよう、Step 1 の前に別名へ移しておく。

```env
NEXT_PUBLIC_SUPABASE_URL=<API_URL の値>
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=<PUBLISHABLE_KEY の値>
```

`npm run dev` はクラウド用の接続先を読み込むため、次のコマンドで起動する。

```
npx next dev --turbopack
```

`http://localhost:3000` を開き、ログイン画面が表示されれば OK。Google カレンダーや Slack 通知などの連携機能は動かないが、起動と画面表示には影響しない。

### Step 5: 終了する

`Ctrl+C` でアプリを止めてから、`.env.local` を削除する。

```bash
# bash
rm .env.local
```

```powershell
# PowerShell
Remove-Item .env.local
```

ローカル Supabase を停止する。データは残り、次回は `npx supabase start` で再開できる。

```
npx supabase stop
```

## 再適用する

テーブルをすべて消して、マイグレーションを適用し直す。

```
npx supabase db reset
npm run db:migrate:docker
```

## 削除する

コンテナとデータを削除する。

```
npx supabase stop --no-backup
```

Docker イメージも削除する。他のプロジェクトのローカル Supabase と共用のイメージも消えるが、次回の起動時に再度ダウンロードされる。

```
docker rmi $(docker images -q "public.ecr.aws/supabase/*")
```

## トラブルシューティング

### `npx supabase` が `SIGKILL` で落ちる（Mac）

インストール済みの CLI が古い。`npm install` を実行してから、やり直す。

### `npx supabase start` が `port is already allocated` で失敗する

他のローカル Supabase が動いている。Docker Desktop の再起動で自動的に再開していることもある。`docker ps` で `supabase_db_<ID>` を確認し、`npx supabase stop --project-id <ID>` で停止する。

### `npm run db:migrate:docker` が「Dockerに接続できません」で止まる

Docker Desktop を起動する。

### `npm run db:migrate:docker` が「DBコンテナが見つかりません」で止まる

先に `npx supabase start` を実行する。

### `npm run db:migrate:docker` が「DBコンテナが複数起動している」で止まる

別プロジェクトの DB への誤適用を防ぐため、何もせずに停止している。このリポジトリ以外のものを停止してから再実行する。

### `npm run db:migrate:docker` が途中のファイルで失敗した

`npx supabase db reset` で空に戻してから再実行する。

### `npm run db:migrate:docker` が「ORDERED_RELATIVE_PATHS が実際のファイルと一致していません」で止まる

エラーに表示されたファイルを、`scripts/apply-local-migrations.cjs` のリストの依存関係を満たす位置に追記する。

### 無視してよい表示

- `WARN: config section [inbucket] is deprecated ...`
- `A new version of Supabase CLI is available`
- コンテナ名に `encrypted_...` が含まれる（`.env.development` の暗号化された `SUPABASE_PROJECT_ID` が使われるため）
