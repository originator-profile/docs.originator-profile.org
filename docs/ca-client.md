---
sidebar_position: 325
---

# OPCA CLI(CA Client)

CA Client (`@originator-profile/ca-client`) は、CA サーバーを使って [Content Attestation (CA)](./opb/ca.md) を発行し、[Content Attestation Set (CAS)](./opb/content-attestation-set.md) として公開するための Node.js パッケージおよび CLI ツールです。  
CA Client で発行する CA の種別は [Article](./opb/ca-model/article.md) です。
その他の種別は [Content Attestation Type Registry](./opb/ca-model/index.mdx#registry) を参照してください。

このドキュメントでは、CLI `opca` コマンドの基本的な使い方を説明します。

## 始め方

### インストール {#install}

[CA Client が対応するバージョンの Node.js](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#environment) を用意したうえで、プロジェクトルートにインストールします。

```sh
npm install --save-dev @originator-profile/ca-client@0.8.0-beta.2
```

### 動作確認

インストールが完了したら、CLI が正しく動作しているか確認してください。

```sh
npx opca --help
```

## 事前準備

### 環境変数の設定

CA を発行するには、利用する CA サーバーのエンドポイント URL と認証情報が必要です。ローカル環境で実行する場合は、プロジェクトルートに `.env` ファイルを作成して以下を設定します。

```dotenv
CA_SERVER_URL=https://ca.example.com/sign
CCSP_CONFIG=CCSP:...
```

| 環境変数        | 設定値                                                                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `CA_SERVER_URL` | CA サーバーのエンドポイント URL                                                                                                                          |
| `CCSP_CONFIG`   | 署名用の OAuth 設定。`CCSP:` に続けて `authType`（`client_secret_post`）、`clientId`、`clientSec`、`tokenUrl` を含む JSON を Base64 エンコードした文字列 |

:::caution
`CCSP_CONFIG` にはクライアントシークレットが含まれるため、Git リポジトリにコミットしないようにしてください。CI 環境では Secrets などに登録して利用します。  
`CCSP_CONFIG` の生成例は [パッケージの README](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#クライアントを生成する) を参照してください。
:::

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
      "match": "^/articles/",
      "selector": "article [itemprop='headline'], article [itemprop='articleBody']"
    }
  ],
  "externalResources": [
    {
      "selector": "[itemprop='articleBody'] img[src]",
      "identifyBy": "cssSelector"
    }
  ],
  "exclude": ["/articles/preview-*"],
  "cas": {
    "path": "/cas/{path}.cas.json"
  }
}
```

| 項目                | 区分 | 設定内容                                                                                                                                                                                                                                                                                                                                       |
| ------------------- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `issuer`            | 必須 | CA サーバーに登録した発行者の OP ID（例: `dns:example.com`）。                                                                                                                                                                                                                                                                                 |
| `origins`           | 任意 | 公開先のオリジン一覧（パスなし）。省略時は各ページの `canonical` または `og:url` に絶対 URL が必要です。                                                                                                                                                                                                                                       |
| `distDir`           | 任意 | ビルド済み HTML の出力先。省略時は `dist/`。                                                                                                                                                                                                                                                                                                   |
| `publicDir`         | 任意 | CAS の保存先。ビルド時に中身が `distDir` にコピーされるディレクトリ。省略時は `public/`。                                                                                                                                                                                                                                                      |
| `selectors`         | 必須 | 署名対象を選ぶルールを 1 件以上指定します。最初に一致したルールを使います。対象を安定して特定できる CSS セレクターが推奨されます。[OPB「Text within DOM Integrity」](./opb/content-integrity-descriptor/text.md#プロパティ)<ul><li>`selector`（必須）: 対象を選ぶ CSS セレクター</li><li>`match`（任意）: ページのパスを絞るパターン</li></ul> |
| `externalResources` | 任意 | 署名する画像や動画などを選ぶ[外部リソースの設定](#external-resources)。省略時または空配列 `[]` の場合、外部リソースは署名対象に含まれません。                                                                                                                                                                                                  |
| `exclude`           | 任意 | 署名対象から除外するページのパスパターン。                                                                                                                                                                                                                                                                                                     |
| `cas.path`          | 任意 | HTML から CAS を参照するパスのひな形。指定する場合は `{path}` が必須です。                                                                                                                                                                                                                                                                     |
| `defaults.author`   | 任意 | ページに著者のメタ情報がない場合に使う著者名の配列。                                                                                                                                                                                                                                                                                           |
| `defaults.editor`   | 任意 | ページに編集者のメタ情報がない場合に使う編集者名の配列。                                                                                                                                                                                                                                                                                       |
| `defaults.genre`    | 任意 | ページにジャンルのメタ情報がない場合に使うジャンル名。                                                                                                                                                                                                                                                                                         |

#### 外部リソースの設定 {#external-resources}

`externalResources` には、署名対象を選ぶルールを配列で指定します。上の例では、記事本文内の画像を署名対象にしています。

| 項目         | 区分 | 設定内容                                                                                       |
| ------------ | ---- | ---------------------------------------------------------------------------------------------- |
| `selector`   | 必須 | 署名する HTML 要素を選ぶ CSS セレクター。                                                      |
| `match`      | 任意 | ルールを適用するページのパスに対する正規表現。省略時は全ページに適用します。                   |
| `identifyBy` | 任意 | 検証時に要素を特定する方法。`"cssSelector"`（推奨・既定値）または `"integrity"` を指定します。 |

- `"cssSelector"` の署名方式、CA に `cssSelector` と `integrity` を記録します。検証時は CSS セレクターで要素を特定するため、HTML に `integrity` 属性を付ける必要はありません。
- `"integrity"` では、`opca inject` が HTML 要素に `integrity` 属性を書き込みます。CA には `cssSelector` を記録せず、検証時は `integrity` 属性の値で要素を特定します。

## 基本的な使い方

### HTML に CAS の参照を挿入する (`inject`)

ビルド済み HTML に対して、CAS を参照する `<script type="application/ca-set+json">` 要素を挿入します。

```sh
npx opca inject
```

`"identifyBy": "integrity"` を指定した場合は、ビルド出力内の外部リソースのハッシュを計算し、該当する要素の `integrity` 属性も追加・更新します。

### CA を発行・同期する (`sync`)

`inject` が挿入した参照をたどり、CA が未発行のページや署名対象・メタデータが変更されたページに対して CA を発行し、CAS を出力します。

```sh
npx opca sync
```

署名 API を呼ばずに HTML と既存 CAS の差分だけを確認したい場合は、`--check` オプションを指定します。

```sh
npx opca sync --check
```

### CA を再発行する (`renew`)

既存の CAS を読み込み、期限切れまたは有効期限のない CA を再署名します。

```sh
npx opca renew
```

期限が切れる前にすべての CA をまとめて更新したい場合は、`--all` オプションを指定します。

```sh
npx opca renew --all
```

:::note
`renew` は既存の CA の内容をそのまま再署名します。記事の本文やメタデータを変更した場合は、ビルド後に `opca sync` を実行してください。
:::

## コマンド一覧

以下は `opca` の主なコマンド一覧です。  
各コマンドの詳細なオプションは [README](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client#readme) を確認してください。

- `opca init` — 初期設定ファイル (`ca.config.json`) を生成する
- `opca inject` — ビルド済み HTML に CAS 参照を挿入し、必要に応じて外部リソースの `integrity` を追加・更新する
- `opca sync` — HTML と CAS を同期し、必要な CA を発行する
- `opca renew` — 既存の CA を再署名する

## 参考情報

- [@originator-profile/ca-client](https://github.com/originator-profile/originator-profile/tree/main/packages/ca-client)
