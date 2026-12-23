---
sidebar_position: 325
---

# OPCA CLI (CA Client)

CA Client (`@originator-profile/ca-client`) は、CA サーバーを使って [Content Attestation (CA)](./opb/ca.md) を発行し、[Content Attestation Set (CAS)](./opb/content-attestation-set.md) として公開するための Node.js パッケージおよび CLI ツールです。  
CA Client で発行する CA の種別は [Article](./opb/ca-model/article.md) です。
その他の種別は [Content Attestation Type Registry](./opb/ca-model/index.mdx#registry) を参照してください。

このドキュメントでは、CLI `opca` コマンドの基本的な使い方を説明します。

## 始め方

### インストール {#install}

[CA Client が対応するバージョンの Node.js](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#environment) を用意したうえで、プロジェクトルートにインストールします。

```sh
npm install --save-dev @originator-profile/ca-client@latest
```

### 動作確認

インストールが完了したら、CLI が正しく動作しているか確認してください。

```sh
npx opca --help
```

## 事前準備

### 環境変数の設定

CA を発行するには、利用する CA サーバーのエンドポイント URL と認証情報が必要です。ローカル環境で実行する場合は、以下の環境変数を設定します。

```sh
export CA_SERVER_URL=https://ca.example.com/sign
export CCSP_CONFIG=CCSP:...
```

| 環境変数        | 設定値                                                                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CA_SERVER_URL` | CA サーバーのエンドポイント URL                                                                                                                          |
| `CCSP_CONFIG`   | 署名用の OAuth 設定。`CCSP:` に続けて `authType`（`client_secret_post`）、`clientId`、`clientSec`、`tokenUrl` を含む JSON を Base64 エンコードした文字列 |

:::caution
`CCSP_CONFIG` にはクライアントシークレットが含まれるため、Git リポジトリにコミットしないようにしてください。CI 環境では Secrets などに登録して利用します。  
`CCSP_CONFIG` の生成例は [パッケージの README](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#クライアントを生成する) を参照してください。
:::

`clientId` などの認証情報は、CA サーバーの提供元から受け取ってください。

### 設定ファイルの作成 (`ca.config.json`)

プロジェクトルートで `opca init` を実行します。
ビルド済み HTML をもとに公開先のオリジンや署名対象の CSS セレクターを調査・提案し、初期設定ファイル `ca.config.json` を作成します。

```sh
npx opca init
```

設定例:

```json
{
  "issuer": "dns:example.com",
  "origins": ["https://example.com"],
  "distDir": "dist",
  "publicDir": "public",
  "selectors": [
    {
      "path": "/articles/**",
      "selector": "article [itemprop='headline'], article [itemprop='articleBody']"
    }
  ],
  "externalResources": [
    {
      "path": "/articles/**",
      "selector": "[itemprop='articleBody'] img[src]"
    }
  ],
  "exclude": ["/articles/preview-*"],
  "cas": {
    "basePath": "/cas"
  }
}
```

| 項目                | 区分 | 設定内容                                                                                                 |
| ------------------- | ---- | -------------------------------------------------------------------------------------------------------- |
| `issuer`            | 必須 | CA サーバーに登録した発行者の OP ID（例: `dns:example.com`）。                                           |
| `origins`           | 任意 | 公開先のオリジン一覧（パスなし）。省略時は各ページの `canonical` または `og:url` に絶対 URL が必要です。 |
| `distDir`           | 任意 | ビルド済み HTML の出力先。省略時は `dist/`。                                                             |
| `publicDir`         | 任意 | CAS の保存先。ビルド時に中身が `distDir` にコピーされるディレクトリ。省略時は `public/`。                |
| `selectors`         | 必須 | 本文の署名対象を選ぶルールを 1 件以上指定します。ページに最初に一致したルールを使います。                |
| `externalResources` | 任意 | 署名する画像や動画などを選ぶルール。省略または空の配列の場合、外部リソースは署名しません。               |
| `exclude`           | 任意 | 署名対象から除外するページのパスを glob パターンで指定します。                                           |
| `cas.basePath`      | 任意 | CAS を配置するディレクトリ。`publicDir` 内のこの場所に出力します。省略時は `/cas`。                      |
| `defaults.author`   | 任意 | ページに著者のメタ情報がない場合に使う著者名の配列。                                                     |
| `defaults.editor`   | 任意 | ページに編集者のメタ情報がない場合に使う編集者名の配列。                                                 |
| `defaults.genre`    | 任意 | ページにジャンルのメタ情報がない場合に使うジャンル名。                                                   |

`selectors` と `externalResources` のルールに指定できる項目は、次の 2 つです。

| 項目       | 区分 | 設定内容                                                                                                       |
| ---------- | ---- | -------------------------------------------------------------------------------------------------------------- |
| `selector` | 必須 | 署名対象の HTML 要素を選ぶ CSS セレクター。                                                                    |
| `path`     | 任意 | ルールを適用するページのパスを glob パターンで指定します（例: `/articles/**`）。省略時は全ページに適用します。 |

本文の `selector` には、対象を安定して特定できる CSS セレクターを指定してください。[OPB「Text within DOM Integrity」](./opb/content-integrity-descriptor/text.md#property)

## 記事の公開・更新 {#publish}

記事を公開・更新するたびに、ビルド、CAS の参照の挿入、CA の発行、デプロイの順に実行します。

### 1. サイトをビルドする {#build}

お使いのサイト生成ツールで、HTML を `distDir` に出力します。

### 2. HTML に CAS の参照を挿入する (`inject`) {#inject}

ビルド済み HTML に対して、CAS を参照する `<script type="application/ca-set+json">` 要素を挿入します。

```sh
npx opca inject
```

### 3. CA を発行・同期する (`sync`) {#sync}

`inject` が挿入した参照をたどり、CA が未発行のページや署名対象・メタデータが変更されたページに対して CA を発行し、CAS を出力します。

```sh
npx opca sync
```

署名 API を呼ばずに HTML と既存 CAS の差分だけを確認したい場合は、`--check` オプションを指定します。

```sh
npx opca sync --check
```

:::caution
`publicDir` に出力された CAS は、リポジトリにコミットするなどして次回以降も残してください。残さない場合、次回の `opca sync` ですべての CA が再発行されます。
:::

### 4. サイトをデプロイする {#deploy}

`sync` が出力した CAS を含めて、サイトを公開します。

## CA の有効期限の更新 (`renew`) {#renew}

既存の CAS を読み込み、期限切れまたは有効期限のない CA を再署名します。

```sh
npx opca renew
```

期限が切れる前にすべての CA をまとめて更新したい場合は、`--all` オプションを指定します。

```sh
npx opca renew --all
```

実行すると `publicDir` の CAS が更新されます。更新された CAS をコミットし、サイトをデプロイすると反映されます。

:::note
`renew` は既存の CA の内容をそのまま再署名します。記事の本文やメタデータを変更した場合は、ビルド後に `opca sync` を実行してください。
:::

## コマンド一覧

以下は `opca` の主なコマンド一覧です。  
各コマンドの詳細なオプションは [README](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#readme) を確認してください。

- `opca init` — 初期設定ファイル (`ca.config.json`) を生成する
- `opca inject` — ビルド済み HTML に CAS 参照を挿入する
- `opca sync` — HTML と CAS を同期し、必要な CA を発行する
- `opca renew` — 既存の CA を再署名する

## 参考情報

- [@originator-profile/ca-client](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client)
