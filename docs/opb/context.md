---
sidebar_position: 102
---

# Contexts, Vocabularies, and Types

## Datatypes

### The `sriString` Datatype

[Verifiable Credentials Data Model v2.0 セクション B.3.1](https://www.w3.org/TR/vc-data-model-2.0/#the-sristring-datatype) の定義に準拠してください (MUST)。使用可能なハッシュについては[ハッシュアルゴリズム](./algorithm.md#hash-algorithm)に準拠してください (MUST)。

例1:

```
sha256-GtNUUolQVlwIkQU9JknWkwkhfdiVmHr/BOnLFFHC5jI=
```

例2:

```
sha256-I4OoejARWbxpTQ1HEccoxIaOIMUjEIgxEfJXJDAjwoI=
sha384-dN4FeVmV5DQb/C8iAY+sBUjLjFfB+knXZJ3RT2GyJg8Tco4SPQYwxNpe2M50b9ON
```

### The `image` Datatype

`image` データ型の値は、 JSON-LD Node Object であり、次のプロパティを含みます。

| Name        | Type     | Description                                                                                                                              |
| ----------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `id`        | `string` | **REQUIRED.** 画像の URL です。                                                                                                          |
| `digestSRI` | `string` | **REQUIRED.** 画像の完全性を保証するためのハッシュ値です。 [`sriString` データ型](#the-sristring-datatype) でなければなりません (MUST)。 |

例:

```json
{
  "id": "https://example.com/image.png",
  "digestSRI": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w="
}
```

#### `image` Datatype の検証

この検証は、利用者に表示する画像が VC の発行時から変わっていないことを保証するためのものです。[OP VC Data Model に準拠した VC の検証](./op-vc-data-model.md#verification)には含まれず、画像を表示するときに行います。

検証者は、`image` データ型のプロパティの画像を利用者に表示する場合、表示する前に次の手順で検証しなければなりません (MUST)。

1. `id` プロパティの URL に GET リクエストを送り画像を取得します。画像は [Fetch Standard](https://fetch.spec.whatwg.org/) にしたがって取得します。HTTP キャッシュに保存された応答を用いてもかまいません (MAY)。
2. 1\. で取得した画像と `digestSRI` プロパティを [SRI セクション 3.3.5](https://www.w3.org/TR/SRI/#does-response-match-metadatalist) に規定されている方法で検証します。
3. 検証を通過した場合、1\. で取得した画像を表示します。表示のために改めて取得してはなりません (MUST NOT)。

検証者は、画像を利用者に表示する必要が生じるまで、この検証のために画像を取得してはなりません (MUST NOT)。表示しない画像の検証は不要です。ただし、設置状況の監視など、画像の検証そのものを目的とする検証者には、この要件を適用しません。

:::note

画像の `id` の URL は、利用者が利用しているコンテンツとは別のオリジンでありえます。表示しない画像を取得すると、利用者がそのコンテンツを利用していることを、必要なくそのオリジンに開示することになります。

また、検証した後に表示のために改めて取得すると、検証していない画像が表示されえます。取得のたびに同じ応答が得られるとは限らないためです。

:::

##### 検証を通過しなかった場合の扱い {#image-verification-failure}

検証者は、検証を通過しなかった画像を利用者に表示してはなりません (MUST NOT)。その画像を参照する VC に記載された情報の扱いは、画像を公開し維持する主体によって異なります。

| 状態                                                                                           | WSP・CA に記載された情報                                                       | PA・WMP に記載された情報 |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------ |
| 画像が `digestSRI` プロパティと一致しない (使用可能なハッシュアルゴリズムがない場合を含みます) | 表示してはなりません (MUST NOT)。信頼性に疑義があることを示すべきです (SHOULD) | 表示してかまいません     |
| `digestSRI` プロパティがない                                                                   | 同上。画像を取得せずに判定します                                               | 表示してかまいません     |
| 画像を取得できない (ネットワークエラー、または成功を示さない HTTP ステータスコード)            | 表示してかまいません                                                           | 表示してかまいません     |

- WSP および CA の画像は、記載された情報を表明する組織自身が公開し維持します。画像の不一致は、その組織が発行した内容との食い違いを意味します。
- PA の画像は、PA の発行者が公開し維持します。WMP の画像は、OP 保有者が登録したものを OP レジストリが公開し維持することがあり、検証者はどちらであるかを判別できません。これらの画像の不備は、OP 保有者の問題とは限りません。
- 画像を取得できないことは、通信障害や設定の不備によっても生じます。検証者は、これを画像の不一致と区別しなければなりません (MUST)。

検証者は、WSP または CA に記載された情報を画像とともに表示する場合、画像の検証が完了するまで、その情報を確認済みとして表示してはなりません (MUST NOT)。

この検証の結果は、OP の有効性の判断、CP からの検証鍵の取得、および他の VC の検証結果に影響しません。

:::info[後方互換性]

後方互換性のため、当面の間、検証者は `digestSRI` プロパティがない画像および `digestSRI` プロパティと一致しない画像について、警告にとどめ、画像および VC に記載された情報を表示してかまいません (MAY)。この扱いの終了時期は未定です。決まり次第、本文書に明記します。

発行者は、`digestSRI` プロパティを正しく設定した VC を発行してください。画像を差し替えるときは、VC を再発行してください。

:::

### The `page` Datatype

`page` データ型の値は、 JSON-LD Node Object であり、次のプロパティを含みます。

| Name   | Type     | Description                              |
| ------ | -------- | ---------------------------------------- |
| `id`   | `string` | **REQUIRED.** Web ページの URL です。    |
| `name` | `string` | **REQUIRED.** Web ページのタイトルです。 |

### The `dateTimeStamp` Datatype

`dateTimeStamp` データ型の値は、 [W3C XML Schema Definition Language (XSD) 1.1 Part 2: Datatypes セクション 3.3.7 dateTime](https://www.w3.org/TR/xmlschema11-2/#dateTime) の `dateTimeStamp` 文字列でなければなりません (MUST)。 JSON-LD Context では http://www.w3.org/2001/XMLSchema#dateTime データ型に対応します。

### The `description` Datatype

https://schema.org/description データ型のサブセットです。文字列または次のプロパティを含む JSON-LD Node Object です。

| Name             | Type     | Description                                                                                                                                                    |
| ---------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `text`           | `string` | **REQUIRED.** テキストコンテンツです。                                                                                                                         |
| `encodingFormat` | `string` | **REQUIRED.** テキストコンテンツの符号化形式です。[MIME タイプ](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/MIME_types)でなければなりません (MUST)。 |

JSON-LD Node Object の例:

```json
{
  "text": "<p>This is an example description in HTML format.</p>",
  "encodingFormat": "text/html"
}
```

:::note[セキュリティの考慮事項]

アプリケーション実装者は、`text/plain` 形式以外のテキストコンテンツについて、次の点に考慮してください。

- テキストコンテンツの別の形式への符号化（例えば、`text/markdown` 形式から `text/html` 形式への変換など）を前提とすることは、変換処理のXSS脆弱性へのリスクから避けるべきです。
- `text/html` 形式のテキストコンテンツを表示に使用する場合は、次のような対策を講じるべきです。
  - 外部リソース読み込みの禁止、または許可リストによる制限
  - CSP 制限を設けた sandbox iframe での描画
  - スタイルシート読み込みの禁止、または許可リストによる制限
- `description` データ型の配列が取得できる場合は、よりセキュリティリスクの少ない形式（`text/plain` 形式など）のテキストコンテンツを優先して参照することを検討してください。

:::

:::note

OP-CIPが開発するアプリケーションでは、HTMLタグの許可リストとして `<br>`, `<p>`, `<ol>`, `<ul>`, `<li>` のみを許可しています。属性の記載は `data-*` 属性を含めて許可されません。

[実装例を参照](https://github.com/originator-profile/originator-profile/blob/v0.4.0-beta.5/packages/ui/src/utils/use-sanitized-html-for-description.ts#L18-L25)

:::

## Contexts

_このセクションは非規範的です。_

### https://originator-profile.org/ns/credentials/v1

_このセクションは非規範的です。_

```json
{
  "@context": {
    "@version": 1.1,
    "@base": "https://originator-profile.org/ns/credentials/v1",
    "@protected": true,
    "op": "https://originator-profile.org/ns/credentials/v1#",
    "image": {
      "@id": "https://originator-profile.org/ns/credentials/v1#image",
      "@context": {
        "@protected": true,
        "id": {
          "@id": "https://schema.org/image",
          "@type": "@id"
        },
        "digestSRI": {
          "@id": "https://www.w3.org/2018/credentials#digestSRI",
          "@type": "https://www.w3.org/2018/credentials#sriString"
        }
      }
    },
    "page": {
      "@id": "https://originator-profile.org/ns/credentials/v1#page",
      "@protected": true,
      "@context": {
        "id": {
          "@id": "https://schema.org/url",
          "@type": "@id"
        },
        "name": "https://schema.org/name"
      }
    },
    "allowedUrl": "https://schema.org/url",
    "annotationScheme": {
      "@id": "https://originator-profile.org/ns/credentials/v1#annotationScheme",
      "@type": "@id",
      "@container": "@set"
    },
    "annotation": "op:ProfileAnnotationPolicy",
    "ProfileAnnotationPolicy": {
      "@id": "https://originator-profile.org/ns/credentials/v1#ProfileAnnotationPolicy",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "name": "https://schema.org/name",
        "description": "https://schema.org/description",
        "ref": "op:page"
      }
    },
    "ContentAttestation": {
      "@id": "https://originator-profile.org/ns/credentials/v1#ContentAttestation",
      "@context": {
        "@protected": true,
        "allowedUrl": "op:allowedUrl",
        "target": {
          "@id": "https://originator-profile.org/ns/credentials/v1#target",
          "@type": "@id"
        }
      }
    },
    "CoreProfile": "https://originator-profile.org/ns/credentials/v1#CoreProfile",
    "Core": {
      "@id": "https://originator-profile.org/ns/credentials/v1#Core",
      "@context": {
        "@protected": true,
        "id": "@id",
        "jwks": {
          "@id": "https://originator-profile.org/ns/credentials/v1#jwks",
          "@type": "@json"
        }
      }
    },
    "ProfileAnnotation": {
      "@id": "https://originator-profile.org/ns/credentials/v1#ProfileAnnotation",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "name": "https://schema.org/name",
        "description": "https://schema.org/description",
        "image": "op:image",
        "annotationScheme": "op:annotationScheme",
        "annotation": "op:annotation"
      }
    },
    "WebMediaProfile": "https://originator-profile.org/ns/credentials/v1#WebMediaProfile",
    "OnlineBusiness": {
      "@id": "https://originator-profile.org/ns/credentials/v1#OnlineBusiness",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "url": "https://schema.org/url",
        "name": "https://schema.org/name",
        "logo": {
          "@id": "https://schema.org/logo",
          "@type": "op:image"
        },
        "email": "https://schema.org/email",
        "telephone": "https://schema.org/telephone",
        "description": "https://schema.org/description",
        "contactPoint": {
          "@id": "https://schema.org/contactPoint",
          "@type": "op:page"
        },
        "informationTransmissionPolicy": {
          "@id": "https://originator-profile.org/ns/credentials/v1#informationTransmissionPolicy",
          "@type": "op:page"
        },
        "publishingPrinciple": {
          "@id": "https://schema.org/publishingPrinciples",
          "@type": "op:page"
        },
        "privacyPolicy": {
          "@id": "https://schema.org/privacyPolicy",
          "@type": "op:page"
        }
      }
    },
    "WebsiteProfile": "https://originator-profile.org/ns/credentials/v1#WebsiteProfile",
    "WebSite": {
      "@id": "https://originator-profile.org/ns/credentials/v1#WebSite",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "name": "https://schema.org/name",
        "image": {
          "@id": "https://schema.org/image",
          "@type": "op:image"
        },
        "description": "https://schema.org/description",
        "allowedOrigin": {
          "@id": "https://originator-profile.org/ns/credentials/v1#allowedOrigin",
          "@type": "https://schema.org/url"
        }
      }
    }
  }
}
```

### https://originator-profile.org/ns/cip/v1

_このセクションは非規範的です。_

```json
{
  "@context": {
    "@version": 1.1,
    "@base": "https://originator-profile.org/ns/cip/v1",
    "@protected": true,
    "cip": "https://originator-profile.org/ns/cip/v1#",
    "op": "https://originator-profile.org/ns/credentials/v1#",
    "IssuerAccreditation": {
      "@id": "https://originator-profile.org/ns/cip/v1#IssuerAccreditation",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "annotationIssuerName": "https://schema.org/name"
      }
    },
    "ProfileAnnotationIssuerRegistration": {
      "@id": "https://originator-profile.org/ns/cip/v1#ProfileAnnotationIssuerRegistration",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "annotationIssuerName": "https://schema.org/name"
      }
    },
    "JP-OrganizationExistenceCertificate": {
      "@id": "https://originator-profile.org/ns/cip/v1#JP-OrganizationExistenceCertificate",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "corporateName": "https://schema.org/legalName",
        "corporateNumber": "https://schema.org/taxID",
        "postalCode": "https://schema.org/postalCode",
        "addressCountry": "https://schema.org/addressCountry",
        "addressRegion": "https://schema.org/addressRegion",
        "addressLocality": "https://schema.org/addressLocality",
        "streetAddress": "https://schema.org/streetAddress"
      }
    },
    "Membership": {
      "@id": "https://originator-profile.org/ns/cip/v1#Membership",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type"
      }
    },
    "AdvertisingQualityCertificate": {
      "@id": "https://originator-profile.org/ns/cip/v1#AdvertisingQualityCertificate",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "verifier": "https://schema.org/name"
      }
    },
    "NewsMediaRegistration": {
      "@id": "https://originator-profile.org/ns/cip/v1#NewsMediaRegistration",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type"
      }
    },
    "JP-LocalGovernmentCertificate": {
      "@id": "https://originator-profile.org/ns/cip/v1#JP-LocalGovernmentCertificate",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type"
      }
    },
    "Article": {
      "@id": "https://originator-profile.org/ns/cip/v1#Article",
      "@context": {
        "@protected": true,
        "headline": "https://schema.org/headline",
        "description": "https://schema.org/description",
        "image": "op:image",
        "datePublished": {
          "@id": "https://schema.org/datePublished",
          "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
        },
        "dateModified": {
          "@id": "https://schema.org/dateModified",
          "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
        },
        "author": "https://schema.org/author",
        "editor": "https://schema.org/editor",
        "genre": "https://schema.org/genre"
      }
    },
    "Advertorial": {
      "@id": "https://originator-profile.org/ns/cip/v1#Advertorial",
      "@context": {
        "@protected": true,
        "headline": "https://schema.org/headline",
        "description": "https://schema.org/description",
        "image": "op:image",
        "datePublished": {
          "@id": "https://schema.org/datePublished",
          "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
        },
        "dateModified": {
          "@id": "https://schema.org/dateModified",
          "@type": "http://www.w3.org/2001/XMLSchema#dateTime"
        },
        "author": "https://schema.org/author",
        "editor": "https://schema.org/editor",
        "sponsor": "https://schema.org/sponsor",
        "genre": "https://schema.org/genre"
      }
    },
    "OnlineAd": {
      "@id": "https://originator-profile.org/ns/cip/v1#OnlineAd",
      "@context": {
        "@protected": true,
        "id": "@id",
        "type": "@type",
        "name": "https://schema.org/name",
        "description": "https://schema.org/description",
        "image": "op:image",
        "genre": "https://schema.org/genre",
        "landingPageUrl": {
          "@id": "https://schema.org/url",
          "@type": "@id"
        },
        "adReportContact": {
          "@id": "https://originator-profile.org/ns/cip/v1#adReportContact",
          "@type": "op:page"
        },
        "adReviewGuidelines": {
          "@id": "https://originator-profile.org/ns/cip/v1#adReviewGuidelines",
          "@type": "op:page"
        },
        "targetingPolicy": {
          "@id": "https://originator-profile.org/ns/cip/v1#targetingPolicy",
          "@type": "op:page"
        },
        "adDataHandlingPolicy": {
          "@id": "https://originator-profile.org/ns/cip/v1#adDataHandlingPolicy",
          "@type": "op:page"
        },
        "adDisplayRationale": {
          "@id": "https://originator-profile.org/ns/cip/v1#adDisplayRationale",
          "@context": {
            "page": {
              "@id": "https://originator-profile.org/ns/cip/v1#page",
              "@type": "op:page"
            },
            "description": "https://schema.org/description"
          }
        }
      }
    },
    "Integrity": {
      "@id": "https://originator-profile.org/ns/cip/v1#integrity",
      "@type": "https://www.w3.org/2018/credentials#sriString"
    },
    "HtmlTargetIntegrity": {
      "@id": "op:HtmlTargetIntegrity",
      "@context": {
        "@protected": true,
        "type": "@type",
        "integrity": "cip:Integrity",
        "cssSelector": "https://schema.org/cssSelector"
      }
    },
    "VisibleTextTargetIntegrity": {
      "@id": "op:VisibleTextTargetIntegrity",
      "@context": {
        "@protected": true,
        "type": "@type",
        "integrity": "cip:Integrity",
        "cssSelector": "https://schema.org/cssSelector"
      }
    },
    "TextTargetIntegrity": {
      "@id": "op:TextTargetIntegrity",
      "@context": {
        "@protected": true,
        "type": "@type",
        "integrity": "cip:Integrity",
        "cssSelector": "https://schema.org/cssSelector"
      }
    },
    "ExternalResourceTargetIntegrity": {
      "@id": "op:ExternalResourceTargetIntegrity",
      "@context": {
        "@protected": true,
        "type": "@type",
        "integrity": "cip:Integrity",
        "cssSelector": "https://schema.org/cssSelector"
      }
    }
  }
}
```
