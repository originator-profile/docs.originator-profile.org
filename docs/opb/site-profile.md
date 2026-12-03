---
sidebar_position: 33
---

# Site Profile

Site Profile は Website Profile を特定のドメインに紐づけるために利用するデータです。

## 用語

本文書に説明のない用語については、[用語](./terminology.md)を参照してください。

- Originator Profile Set (OPS)
- Core Profile (CP)
- Profile Annotation (PA)
- Web Media Profile (WMP)
- Website Profile (WSP)
- Site Profile (SP)

## Site Profile

Site Profile は OPS と WSP をまとめた次のような JSON です。

| Name          | Type       | Description                    |
| ------------- | ---------- | ------------------------------ |
| `originators` | `object[]` | **REQUIRED.** OPS です。       |
| `sites`       | `string[]` | **REQUIRED.** WSP の配列です。 |

:::note

`sites` プロパティには同じサブジェクトの WSP を含めてください。つまり、配列に2つ以上のWSPを持つ場合は[国際化](#internationalization)を目的としているはずです。

:::

非規範的な例を示します。

```json
{
  "originators": [
    {
      "core": "eyJ...",
      "annotations": ["eyJ...", "eyJ..."],
      "media": ["eyJ..."]
    },
    {
      "core": "eyJ...",
      "annotations": ["eyJ..."],
      "media": ["eyJ..."]
    }
  ],
  "sites": ["eyJ..."]
}
```

## 方法

クライアントがオリジンの `/.well-known/sp.json` にアクセスすると Site Profile が得られるようにしてください。

### リクエスト

あるドメインの WSP を得たいときは、そのドメインの `/.well-known/sp.json` に HTTP GET リクエストを送ります。

次の例は example.com の Site Profile を得るリクエストです。

```http
GET /.well-known/sp.json HTTP/1.1
Host: example.com
```

次の例はそのレスポンスです。

```http
HTTP/1.1 200 OK
Content-Type: application/json
...: ...

...
```

:::note

実装者は `Accept-Language` リクエストヘッダーがユーザーにとってプライベートな性質があると考える情報が明らかになる (ユーザーがどの民族に属しているかなど) ことを加味してプライバシーに配慮した実装をしなければなりません。 具体的には、ログとして収集する範囲に `Accept-Language` を含めない、ログを保持する期間を定める、プライバシーポリシーによって `Accept-Language` の取扱いを明示するなどです。

:::

### レスポンス

Site Profile の　well-known パスへの GET リクエストに対して Site Profile を返す場合、ステータスコードは200で、ボディーを Site Profile にしてください (MUST)。
サーバーはリクエストに `Accept-Language` ヘッダーが含まれる場合、 [RFC 4647 セクション 3](https://www.rfc-editor.org/rfc/rfc4647.html#section-3) に従って WSP および OPS の言語を選択しなければなりません (MUST)。

## 国際化 {#internationalization}

Site Profile 配布者は、アプリケーションがロケールに応じて VCs を抽出できるように、`sites` プロパティに異なる言語が指定された 2 つ以上の VCs を含めて配布することができます (MAY)。

VCs への言語の指定方法は [OP VC Data Model の国際化](/opb/op-vc-data-model.md#internationalization)に準じます。

`originators` プロパティの国際化方法は [Originator Profile Set の国際化](/opb/originator-profile-set.md#internationalization)に準じます。

## 検証プロセス {#verification}

_このセクションは非規範的です。_

@originator-profile/verify において実装されている検証処理は次のプロセスでおこなわれます。

検証プロセスで扱うデータの構造については次のリファレンスを確認してください。

- SiteProfileInvalid
- SiteProfileVerifyFailed
- 検証済み SP

OPS の検証プロセスの詳細は [OPS の検証](./originator-profile-set.md#verification) に準じます。また、WSP の検証プロセスの詳細は [WSP の検証](./website-profile.md#verification) に準じます。

```mermaid
flowchart TD
    Start((検証開始)) --> Input[入力:<br>* Site Profile<br>* CP 発行者の検証鍵<br>* CP 発行者の OP ID<br>* 検証者があらかじめ保持する OPS<br>* Site Profile が提示された Web ページのオリジン]
    Input --> DecodeOps{OPS の復号}
    DecodeOps -- 失敗 --> SiteProfileInvalid[SiteProfileInvalid の返却]
    SiteProfileInvalid --> End
    DecodeOps -- 成功 --> VerifyOps{OPS の検証}
    VerifyOps -- 失敗 --> SiteProfileVerifyFailed[SiteProfileVerifyFailed<br>の返却]
    SiteProfileVerifyFailed --> End((検証終了))
    VerifyOps -- 成功 --> DecodeWsp{WSP の復号}
    DecodeWsp -- 失敗 --> SiteProfileInvalid
    DecodeWsp -- 成功 --> VerifyWsp{WSP の検証}
    VerifyWsp -- 失敗 --> SiteProfileVerifyFailed
    VerifyWsp -- 成功 --> VerifiedSp[検証済み SP の返却]
    VerifiedSp --> End
```

提示する WSP を指定して検証範囲を絞り込む場合 ([提示対象による絞り込み](./verifier-processing-model/site-profile.mdx#presentation-target)) の検証処理は、次のプロセスでおこなわれます。

```mermaid
flowchart TD
    Start((検証開始)) --> Input[入力:<br>* Site Profile<br>* CP 発行者の検証鍵<br>* CP 発行者の OP ID<br>* 検証者があらかじめ保持する OPS<br>* Site Profile が提示された Web ページのオリジン<br>* 提示する WSP を選ぶ言語]
    Input --> DecodeWsp{WSP の復号}
    DecodeWsp -- 失敗 --> SiteProfileInvalid[SiteProfileInvalid の返却]
    SiteProfileInvalid --> End((検証終了))
    DecodeWsp -- 成功 --> SelectWsp[提示する WSP を 1 つ選ぶ]
    SelectWsp --> DecodeOps{OPS の復号}
    DecodeOps -- 失敗 --> SiteProfileInvalid
    DecodeOps -- 成功 --> Range[WSP の発行者から PA / WMP の<br>発行者をたどり、検証する OP を定める]
    Range --> VerifyOps{範囲内の OP の検証}
    VerifyOps -- 失敗 --> SiteProfileVerifyFailed[SiteProfileVerifyFailed<br>の返却]
    SiteProfileVerifyFailed --> End
    VerifyOps -- 成功 --> VerifyWsp{提示する WSP の検証}
    VerifyWsp -- 失敗 --> SiteProfileVerifyFailed
    VerifyWsp -- 成功 --> VerifiedSp[検証済み SP の返却]
    VerifiedSp --> End
```

検証結果は、検証しなかった WSP と OP のペイロードを含みません。
