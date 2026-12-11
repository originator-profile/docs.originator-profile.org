---
sidebar_position: 2
---

# Sign

:::note

このページは翻訳中です。

:::

[Sign](https://playground.originator-profile.org/app/sign) は、Originator Profile における [Content Attestation (CA)](/opb/ca/) および [Site Profile (SP)](/opb/site-profile) を発行できるツールです。
発行した CA と SP の設置については [Content Attestation の設置](../tutorial/cas-setup-guide.md) と [Site Profile の設置](../tutorial/sp-setup-guide.md) をご確認ください。

- CA：コンテンツ（記事・広告など）の発行者や内容が改ざんされていないことを示す、署名付きのデータ
- SP：Web サイトとその運営組織の情報を示し、サイトに設置するデータ

:::note

初めてご利用の方は [Getting Started](../getting-started.md) もしくは [Originator Profile (OP) 対応ガイド](../tutorial/index.mdx)からご参照ください。

:::

## Sign の使い方

### 画面の説明

![](../assets/sign.png)

Sign の画面は、以下のレイアウトと操作性になっています。

- 画面の左側が入力フォーム、右側が出力結果（発行された結果）です。
- 必須項目が入力されており、バリデーションを通過すると「Sign」ボタンを押下することができます。
- 「Sign」ボタンを押下した際、Basic 認証を求められた場合は [Playground](https://playground.originator-profile.org/#description/playgroundoriginator-profileorg) の認証情報を入力してください。
- 出力された JWT をコピーして、各設置ガイドの手順で使います。

### Content Attestation タブ

Content Attestation タブでは、CA を発行できます。各項目の仕様は [Content Attestation (CA) データモデル](/opb/ca/#properties)をご確認ください。  
用途に合わせて以下の2つのモードを提供しています。

#### Playground モード

Playground モードは試験用の環境です。
Playground 環境を使用して、CA の発行をテストできます。  
「CA Server Settings」のチェックボックスがオフ（初期状態）のときは、このモードになります。

:::note

Playground モードで発行した CA は本番環境では使用できません。詳しくは [Playground のガイド](../playground.md)を参照してください。

:::

#### CA Server モード

CA Server モードは本番用の環境です。
本番環境の CA Server を使って CA を発行します。  
「CA Server Settings」のチェックボックスをオンにし、以下の項目をすべて入力してください。入力が欠けていると「Sign」ボタンは押下できません。

| 項目   | 内容                                                                                                                                                                                                                                                       | 例                |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| issuer | CA 発行者の [OP ID](../opb/op-id.md) を入力してください。                                                                                                                                                                                                  | `dns:example.com` |
| ccsp   | ccspConfig の値。ccspConfig の内容や作成の仕方に関しては [CA Client](https://www.npmjs.com/package/@originator-profile/ca-client) を参照してください。**注意:** シークレットを含む値が Playground のサーバーへ送信されるため、取り扱いにはご注意ください。 | `CCSP:eyJ...`     |

:::note

本番環境の CA Server を使用する場合は [Originator Profile (OP) 対応ガイド](../tutorial/index.mdx) を参照してください。

:::

#### 項目入力と JSON 入力

入力フォームでは、**項目入力** と **JSON 入力** の両方に対応しています。
選択する **CA Type** （`Article` など）によって利用できる項目が変化します。各プロパティの詳細な仕様は、[CA Type のドキュメント](../opb/ca-model/index.mdx)および次の各 CA Type のページをご確認ください。
後述の表にも必須 (REQUIRED) か任意 (OPTIONAL) かを記載していますが、CA Type によって異なる場合があるため、最終的には各 CA Type のページに従ってください。

- `Advertorial`: [Content Attestation of Advertorial](../opb/ca-model/advertorial.md)
- `Article`: [Content Attestation of Article Type](../opb/ca-model/article.md)
- `Audio`: [Content Attestation of Audio](../opb/ca-model/audio.md)
- `Document`: [Content Attestation of Document](../opb/ca-model/document.md)
- `Image`: [Content Attestation of Image](../opb/ca-model/image.md)
- `OnlineAd`: [Content Attestation of Online Ad Type](../opb/ca-model/online-ad.md)
- `Video`: [Content Attestation of Video](../opb/ca-model/video.md)

##### 共通項目

| 項目         | プロパティ               | 内容                                                                                                                                                                                                                                                                                                   | 入力例                                                |
| ------------ | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| 言語         | `@language`              | **SHOULD.** 使用している言語を入力してください。これはトップレベルのプロパティではなく、 `@context` の末尾に入る値です。                                                                                                                                                                               | `en-US`                                               |
| 発行者       | `issuer`                 | **REQUIRED.** CA 発行者の [OP ID](../opb/op-id.md) を入力してください。                                                                                                                                                                                                                                | `dns:example.com`                                     |
| 掲載先 URL   | `allowedUrl`             | **REQUIRED.** CA の対象コンテンツが掲載されるページの URL（URL Pattern 形式で `*` が使えます）を入力してください。カンマ区切りで複数指定できます。                                                                                                                                                     | `https://example.com/*`                               |
| CA ID        | `credentialSubject.id`   | **OPTIONAL.** CA ID を指定すると CA を更新します。CA を新規に発行する場合は指定しないでください。CA ID を未指定にした場合は自動生成されます。                                                                                                                                                          | `urn:uuid:78550fa7-f846-4e0f-ad5c-8d34461cb95b`       |
| CA Type      | `credentialSubject.type` | **REQUIRED.** CA Type を選択してください。選択した CA Type によって入力できる項目が変わります。                                                                                                                                                                                                        | `Article`                                             |
| Target Type  | `target.type`            | **REQUIRED.** Content Integrity Type を選択してください。どのタイプを選択するべきかは [Content Integrity Descriptor](../opb/content-integrity-descriptor/index.mdx) や [検証対象のコンテンツ・HTML 要素について](../tutorial/ca-target.md) を参照してください。                                        | `TextTargetIntegrity`                                 |
| CSS Selector | `target.cssSelector`     | **REQUIRED.** `ExternalResourceTargetIntegrity` の場合は **OPTIONAL.** 対象要素を指定する CSS セレクターを入力してください。 CSS セレクターについては[検証対象のコンテンツ・HTML 要素についての CSS セレクターについてのセクション](../tutorial/ca-target.md#about-css-selectors) を参照してください。 | `#main`                                               |
| Content      | `target.content`         | **REQUIRED.** `target.integrity` を指定する場合は省略可能です。対象コンテンツのデータを入力してください。 integrity を入力せずこの項目を入力した場合は、この項目に入力されたデータをもとに integrity が自動計算されます。                                                                              | `data:text/html,<div id="main">Hello, world!</div>`   |
| Integrity    | `target.integrity`       | **OPTIONAL.** 対象コンテンツの integrity 値を入力してください。 integrity 値については[検証対象のコンテンツ・HTML 要素について](../tutorial/ca-target.md#about-integrity-1) を参照してください。                                                                                                       | `sha256-GtNUUolQVlwIkQU9JknWkwkhfdiVmHr/BOnLFFHC5jI=` |

##### CA Type ごとの項目（credentialSubject）

選択した CA Type に応じて、以下の項目が表示・利用可能になります。プロパティはすべて credentialSubject 配下です。

| 項目                       | 対象 CA Type                                                                | プロパティ                       | 内容                                                                                                                                             | 入力例                                                |
| -------------------------- | --------------------------------------------------------------------------- | -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| 見出し                     | `Article`、`Advertorial`                                                    | `headline`                       | **REQUIRED.** 記事の見出しを入力してください。                                                                                                   | `<記事のタイトル>`                                    |
| 説明                       | `Article`、`Advertorial`、`OnlineAd`、`Audio`、`Image`、`Document`、`Video` | `description`                    | **REQUIRED.** コンテンツの説明を入力してください。                                                                                               | `<コンテンツの説明>`                                  |
| 画像 URL                   | `Article`、`Advertorial`、`OnlineAd`、`Audio`、`Image`、`Document`、`Video` | `image.id`                       | **OPTIONAL.** コンテンツのサムネイル画像の URL を入力してください。                                                                              | `https://media.example.com/image.png`                 |
| 画像 digestSRI             | `Article`、`Advertorial`、`OnlineAd`、`Audio`、`Image`、`Document`、`Video` | `image.digestSRI`                | **OPTIONAL.** 画像 URL を指定する場合は **REQUIRED.** 画像の完全性を保証するためのハッシュ値を入力してください。省略した場合は自動計算されます。 | `sha256-WNn1owxcJX6uwrNFOhPX+npz4j46s3a1cExjX5wWVxw=` |
| ジャンル                   | `Article`、`Advertorial`、`OnlineAd`、`Audio`、`Image`、`Document`、`Video` | `genre`                          | **OPTIONAL.** ジャンルを入力してください。                                                                                                       | `Arts & Entertainment`                                |
| 著者名                     | `Article`、`Advertorial`                                                    | `author`                         | **OPTIONAL.** 著者名を入力してください。カンマ区切りで複数指定できます。                                                                         | `John Doe`                                            |
| 編集者名                   | `Article`、`Advertorial`                                                    | `editor`                         | **OPTIONAL.** 編集者名を入力してください。カンマ区切りで複数指定できます。                                                                       | `Jane Smith`                                          |
| 公開日時                   | `Article`、`Advertorial`                                                    | `datePublished`                  | **OPTIONAL.** 公開日時を [`dateTimeStamp` データ型](../opb/context.md#the-datetimestamp-datatype)の形式で入力してください。                      | `2023-07-04T19:14:00Z`                                |
| 更新日時                   | `Article`、`Advertorial`、`Audio`、`Image`、`Document`、`Video`             | `dateModified`                   | **OPTIONAL.** 更新日時を [`dateTimeStamp` データ型](../opb/context.md#the-datetimestamp-datatype)の形式で入力してください。                      | `2023-07-04T19:14:00Z`                                |
| 広告タイトルまたはタイトル | `OnlineAd`、`Audio`、`Image`、`Document`、`Video`                           | `name`                           | **REQUIRED.** コンテンツのタイトル名を入力してください。                                                                                         | `<広告のタイトル>`                                    |
| ランディングページ URL     | `OnlineAd`                                                                  | `landingPageUrl`                 | **OPTIONAL.** ランディングページの URL を入力してください。                                                                                      | `https://advertiser.example.com`                      |
| 報告窓口 URL               | `OnlineAd`                                                                  | `adReportContact.id`             | **OPTIONAL.** 広告に対する報告窓口の URL を入力してください。                                                                                    | `https://ad.example.com/contact`                      |
| 報告窓口名                 | `OnlineAd`                                                                  | `adReportContact.name`           | **OPTIONAL.** 広告に対する報告窓口の名前を入力してください。                                                                                     | `広告に対する報告窓口`                                |
| 審査ガイドライン URL       | `OnlineAd`                                                                  | `adReviewGuidelines.id`          | **OPTIONAL.** 広告審査ガイドラインの URL を入力してください。                                                                                    | `https://ad.example.com/guidelines`                   |
| 審査ガイドライン名         | `OnlineAd`                                                                  | `adReviewGuidelines.name`        | **OPTIONAL.** 広告審査ガイドラインの名前を入力してください。                                                                                     | `広告審査ガイドライン`                                |
| ターゲティング方針 URL     | `OnlineAd`                                                                  | `targetingPolicy.id`             | **OPTIONAL.** ターゲティング方針に関するポリシーの URL を入力してください。                                                                      | `https://ad.example.com/targeting`                    |
| ターゲティング方針名       | `OnlineAd`                                                                  | `targetingPolicy.name`           | **OPTIONAL.** ターゲティング方針に関するポリシーの名前を入力してください。                                                                       | `ターゲティング方針に関するポリシー`                  |
| データ取扱い説明 URL       | `OnlineAd`                                                                  | `adDataHandlingPolicy.id`        | **OPTIONAL.** 広告配信に関する情報の取り扱いについての説明の URL を入力してください。                                                            | `https://ad.example.com/datahandling`                 |
| データ取扱い説明名         | `OnlineAd`                                                                  | `adDataHandlingPolicy.name`      | **OPTIONAL.** 広告配信に関する情報の取り扱いについての説明の名前を入力してください。                                                             | `広告配信に関する情報の取り扱いについての説明`        |
| 表示理由ページ URL         | `OnlineAd`                                                                  | `adDisplayRationale.page.id`     | **OPTIONAL.** 広告が表示されている理由の URL を入力してください。                                                                                | `https://ad.example.com/rationale`                    |
| 表示理由ページ名           | `OnlineAd`                                                                  | `adDisplayRationale.page.name`   | **OPTIONAL.** 広告が表示されている理由の名前を入力してください。                                                                                 | `この広告が表示されている理由`                        |
| 表示理由の説明             | `OnlineAd`                                                                  | `adDisplayRationale.description` | **OPTIONAL.** 広告が表示されている理由を入力してください。                                                                                       | `現在閲覧中のコンテンツと関連性が高いため。`          |
| スポンサー名               | `Advertorial`                                                               | `sponsor`                        | **OPTIONAL.** スポンサー名を入力してください。カンマ区切りで複数入力可能です。                                                                   | `<スポンサー名>`                                      |
| 作成日時                   | `Audio`、`Image`、`Document`、`Video`                                       | `dateCreated`                    | **OPTIONAL.** コンテンツが作成された日時を [`dateTimeStamp` データ型](../opb/context.md#the-datetimestamp-datatype)の形式で入力してください。    | `2023-07-04T19:14:00Z`                                |
| 作成者名                   | `Audio`、`Image`、`Document`、`Video`                                       | `creator`                        | **OPTIONAL.** コンテンツの作成者を入力してください。                                                                                             | `山田花子`                                            |
| 符号化形式                 | `Audio`、`Image`、`Document`、`Video`                                       | `encodingFormat`                 | **OPTIONAL.** コンテンツの符号化形式を入力してください。                                                                                         | `video/mp4`                                           |

:::info[注意]

`OnlineAd` では `name` 、 `description` 、 `image` プロパティはそれぞれ OPTIONAL ですが、3つのうち少なくとも1つを含まなければなりません (MUST)。

:::

### Site Profile タブ

Site Profile タブでは、SP を発行することができます。各項目の仕様は [Website Profile (WSP) データモデル](/opb/website-profile/#properties)および [Site Profile (SP)](/opb/site-profile/)をご確認ください。

:::note

Site Profile タブでは、Playground 環境を利用した SP のみの発行となるため、発行した SP は本番環境では使用できません。詳しくは [Playground のガイド](../playground.md)を参照してください。
また、本番用の SP を発行したい場合は [Site Profile の設置](../tutorial/sp-setup-guide.md)を参照してください。

:::

#### 項目入力と JSON 入力

入力フォームでは、**項目入力** と **JSON 入力** の両方に対応しています。
各プロパティの詳細な仕様は、[Website Profile (WSP) データモデル](/opb/website-profile/#properties)および [Site Profile (SP)](/opb/site-profile/)をご確認ください。

##### Website Profile の項目

| 項目           | プロパティ                          | 内容                                                                                                                     | 入力例                                                |
| -------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| 発行者         | `issuer`                            | **REQUIRED.** Web サイト保有組織の [OP ID](../opb/op-id.md) を入力してください。                                         | `dns:example.com`                                     |
| Web サイト URL | `credentialSubject.id`              | **REQUIRED.** Web サイトの URL を入力してください。                                                                      | `https://example.com`                                 |
| 掲載オリジン   | `credentialSubject.allowedOrigin`   | **REQUIRED.** SP を配置するオリジンを入力してください。カンマ区切りで複数指定できます。                                  | `https://example.com`                                 |
| 言語           | `@language`                         | **SHOULD.** 使用している言語を入力してください。これはトップレベルのプロパティではなく、 `@context` の末尾に入る値です。 | `en-US`                                               |
| サイト名       | `credentialSubject.name`            | **REQUIRED.** Web サイトの名称を入力してください。                                                                       | `サンプル Web サイト`                                 |
| 説明           | `credentialSubject.description`     | **OPTIONAL.** Web サイトの説明を入力してください。                                                                       | `<Webサイトの説明>`                                   |
| 画像 URL       | `credentialSubject.image.id`        | **OPTIONAL.** Web サイトのサムネイル画像の URL を入力してください。                                                      | `https://media.example.com/image.png`                 |
| 画像 digestSRI | `credentialSubject.image.digestSRI` | **OPTIONAL.** 画像 URL を指定する場合は **REQUIRED.** 画像の完全性を保証するためのハッシュ値を入力してください。         | `sha256-Upwn7gYMuRmJlD1ZivHk876vXHzokXrwXj50VgfnMnY=` |

##### Originator Profile Set の項目

Originator Profile Set の項目として使用する Core Profile / Profile Annotation / Web Media Profile については [Playground の `/sp` エンドポイント](https://playground.originator-profile.org/#tag/sp)に記載のある値を使用してください。

| 項目                | プロパティ    | 内容                                                                                | 入力例   |
| ------------------- | ------------- | ----------------------------------------------------------------------------------- | -------- |
| Core Profile        | `core`        | **REQUIRED.** [Core Profile](../opb/cp.md) を入力してください。                     | `eyJ...` |
| Profile Annotations | `annotations` | **OPTIONAL.** [Profile Annotation](../opb/pa.md) を入力してください。               | `eyJ...` |
| Web Media Profile   | `media`       | **OPTIONAL.** [Web Media Profile](../opb/web-media-profile.md) を入力してください。 | `eyJ...` |

### インポート機能

Content Attestation タブおよび Site Profile タブの右上にある「インポート」ボタンから、発行済み（署名済み）の CA または SP を読み込むことができます。

1. 「インポート」ボタンを押下してダイアログを開きます。
2. ダイアログに以下の形式でデータを貼り付けます。

- **Content Attestation タブの場合:** JWT 文字列（例: `eyJ...`）
  ※Playground の出力形式（`["eyJ..."]`）からコピーする場合は、外側の配列の括弧や引用符を除いた文字列のみを貼り付けてください。
- **Site Profile タブの場合:** JSON（例: `{"originators": [...], "sites": ["eyJ...", ...]}`）

3. 「取り込む」ボタンを押下すると、入力フォームに反映され、内容を再編集することができます。

:::note
インポート機能にて既存の CA/SP を読み込むと `integrity` や `CA ID` が残った状態で編集が可能になります。
`Content` を変更する場合は、古い `integrity` が残ったまま署名されないよう、必要に応じて値を削除（クリア）または更新してください。
また、`CA ID` が残ったままだと、新規発行ではなく更新として扱われるためご注意ください。
:::
