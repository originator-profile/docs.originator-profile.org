---
tags:
  - Content Integrity Descriptor
  - Web Media Specific Model
---

# External Resource Integrity

## 概要

本文書で定義される External Resource Integrity は画像や動画などの外部リソースファイルの完全性を保証するための Content Attestation (CA) のプロパティです。 URL が参照するリソースの完全性を保証できる一方で、扱える URL はユーザーエージェントに依らず同じバイト列をレスポンスとして返却するものに限られます。

:::note

この External Resource Integrity について実証実験の参加企業の方々からフィードバックをいただく予定です。また関連する仕様のアップデートの状況を見ながらよりよい方法を将来追加する可能性があります。

参考: 画像加工を伴う CDN 利用時の検証可能化方法の検討

:::

## 範囲

- [コンテンツネゴシエーション](https://developer.mozilla.org/docs/Web/HTTP/Content_negotiation)による動的なリソースは本文書の範囲外です。

## 用語

本文書に説明のない用語については、[用語](../terminology.md)を参照してください。

- Content Attestation (CA)

## External Resource Integrity の形式

JSON オブジェクトでなければなりません。
External Resource Integrity の具体例を次に示します。

```json
{
  "type": "ExternalResourceTargetIntegrity",
  "cssSelector": "#hero-image",
  "integrity": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w="
}
```

以下のプロパティが定義されます:

| Name          | Type     | Description                                                                                                                                                                                                                                                                            |
| ------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`        | `string` | **REQUIRED.** 必ず `ExternalResourceTargetIntegrity` でなければなりません (MUST)。                                                                                                                                                                                                     |
| `integrity`   | `string` | **REQUIRED.** [`sriString` データ型](../context.md#the-sristring-datatype) でなければなりません (MUST)。使用可能なハッシュ関数については[ハッシュアルゴリズム](../algorithm.md#hash-algorithm)に準拠してください (MUST)。具体例: `sha256-4HLmAAYVRClrk+eCIrI1Rlf5/IKK0+wGoYjRs9vzl7U=` |
| `cssSelector` | `string` | **OPTIONAL.** 必ず [CSS セレクター (Selectors Level 3)](https://www.w3.org/TR/selectors-3/) でなければなりません (MUST)。このプロパティがある場合、対象となる HTML 要素の特定に `integrity` 属性ではなく CSS セレクターを使用します。具体例: `#hero-image`                             |

:::note

CA 発行者は、ページの動的な変化によらず `cssSelector` がマッチする要素が変わらないように `cssSelector` を指定してください (RECOMMENDED)。たとえば、`cssSelector` に `img` などのタグ名だけを指定するのではなく、 `#hero-image`, `img.rareClassName` のようにより詳細な CSS セレクターを指定してください。対象要素を安定的に一意に特定するような CSS セレクターがないときには、ページを更新して、対象要素に id 属性を指定するなどして特定しやすいようなページ設計をしてください (RECOMMENDED)。

:::

## 対象要素 {#target-elements}

External Resource Integrity の検証で取得してよいのは、検証を開始する時点で Document 内の対象要素が参照しているリソースに限られます (MUST)。検証者は、CA の記載だけを根拠に、Document が参照していない URL のリソースを取得してはなりません (MUST NOT)。

:::note

External Resource Integrity は、Document に含まれるコンテンツの完全性を確認するためのものです。取得する対象を Document が参照するリソースに限ることで、CA の発行者が、Document の作成者の意図しない相手への通信を検証者に発生させることを防ぎます。

:::

External Resource Integrity の検証対象となる HTML 要素は、[HTML Standard 4.8 Embedded content](https://html.spec.whatwg.org/multipage/embedded-content.html) に定義される要素のうち、次の表に列挙するものに限られます (MUST)。検証者は、表にない要素のリソースを取得してはなりません (MUST NOT)。表にない要素は検証対象から除きます。取得する URL に用いる `currentSrc` が空文字列の場合 (リソースの読み込み前や、`currentSrc` を実装しない環境など)、検証者は、その `currentSrc` を持つ `img` 要素、`video` 要素、`audio` 要素の `src` 属性を解決した URL を代わりに使用してもかまいません (MAY)。

表の `src` 属性の URL は、当該要素のノード文書を基準に [encoding-parse a URL](https://html.spec.whatwg.org/multipage/urls-and-fetching.html#encoding-parsing-a-url) で解決したものを使用します。

表の request destination の列は、ユーザーエージェントがその要素のリソースを読み込むときの [request destination](https://fetch.spec.whatwg.org/#concept-request-destination) を参考として示すものです。検証者がリソースを取得するときの request destination は規定しません。

| 要素                              | 取得する URL                                                                                                     | request destination (参考)            | 備考                                                                                                       |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `img`                             | [`HTMLImageElement.currentSrc`](https://html.spec.whatwg.org/multipage/embedded-content.html#dom-img-currentsrc) | `image`                               | `src` 属性と `srcset` 属性、`picture` 要素内の `source` 要素の候補のうちユーザーエージェントが選択したもの |
| `picture`                         | 子の `img` 要素の `currentSrc`                                                                                   | `image`                               | `picture` 要素自身は URL を持たないため、子の `img` 要素の URL を使用                                      |
| `source` (親が `video` / `audio`) | `src` 属性                                                                                                       | 親要素に応じて `video` または `audio` | 親要素で選択されたかどうかによらない                                                                       |
| `video`                           | [`HTMLMediaElement.currentSrc`](https://html.spec.whatwg.org/multipage/media.html#dom-media-currentsrc)          | `video`                               | `poster` 属性の URL は対象外                                                                               |
| `audio`                           | [`HTMLMediaElement.currentSrc`](https://html.spec.whatwg.org/multipage/media.html#dom-media-currentsrc)          | `audio`                               |                                                                                                            |
| `track`                           | `src` 属性                                                                                                       | `track`                               | WebVTT などの字幕・チャプターファイル                                                                      |

:::note[検討中の要素]

次の要素や属性は、将来の版で対象に加えることを検討しています。

- `picture` 要素内の `source` 要素: 選択されたかどうかによらず `srcset` 属性の候補を検証する案。選択された候補のリソースは、上表の `picture` 要素または `img` 要素として検証できます
- `embed` 要素: `type` 属性が画像・動画・音声の MIME タイプである場合に限って対象とする案
- `object` 要素: `data` 属性と `type` 属性を同様に限定して対象とする案
- `map` 要素と `area` 要素: `area` 要素の `href` 属性は、外部リンクの検証 ([#127](https://github.com/originator-profile/docs.originator-profile.org/issues/127)) とあわせて検討します
- インライン SVG (`svg` 要素): [HTML Fragment Integrity](./html.md) でも扱えますが、適しているとは限らないため検討を続けます。`img` 要素から参照される外部 SVG ファイルは、上表の `img` 要素として扱えます
- MathML (`math` 要素)
- `video` 要素の `poster` 属性

:::

:::info[対象外とした要素]

次の要素やリソースは対象外です。それぞれ次の手段を使用してください。

- `iframe` 要素: 入れ子の文書に CA Set を設置し、その文書で検証してください
- `script` 要素、`link` 要素、`style` 要素: [Subresource Integrity](https://www.w3.org/TR/SRI/) の `integrity` 属性を使用してください
- `a` 要素: `href` 属性のリソースはユーザー操作によって遷移・ダウンロードされるもので、自動的には読み込まれません。外部リンクの検証の検討状況は [#127](https://github.com/originator-profile/docs.originator-profile.org/issues/127) を参照してください
- フォーム関連の要素 (`input type="image"` など) や CSS で取得されるリソース (`background-image` プロパティ、`content` プロパティなど): 検証対象とする画像は `img` 要素で表示してください
- スクリプトから `fetch()` や `XMLHttpRequest` で取得されるリソース: 表に挙げた要素として文書に挿入して表示してください
- Adaptive Bitrate Streaming (HLS、DASH など) で配信される動画: 単一の動画ファイルとして配信し、`video` 要素で表示してください。ストリーミング配信される動画の完全性を保証する仕組みは、External Resource Integrity とは別に検討しています

:::

:::note[セキュリティの考慮事項]

対象要素を限定するのは、ページ作成者が意図しない URL へのリクエストを検証者が発生させないためです。そのようなリクエストは、[SRI セクション 5.3](https://www.w3.org/TR/sri/#cross-origin-data-leakage) に述べられるクロスオリジン情報のリークにつながる可能性があります。

また、攻撃者が既知あるいは事前に計算したハッシュ値により、[同一オリジンポリシー](https://developer.mozilla.org/ja/docs/Web/Security/Same-origin_policy)に違反してクロスオリジンリソースの内容を推測することを防ぐために、SRI 検証結果をクロスオリジンリソースの読み込み可否に使用する場合には、事前に[CORS](https://developer.mozilla.org/ja/docs/Web/HTTP/Guides/CORS) プロトコルを使用してクロスオリジンリソースがリクエスト元と明示的に共有されていることを確認してください。

:::

## リソースの取得 {#resource-fetching}

検証者は、可能な場合、ユーザーエージェントが対象要素のために取得した応答を検証に用いるべきです (SHOULD)。

ユーザーエージェントが取得した応答を利用できない検証者は、[対象要素](#target-elements)の表に示す URL から改めて取得してもかまいません (MAY)。

検証を開始する時点でユーザーエージェントがまだ取得していないリソースも、対象要素が参照している場合は取得してかまいません (MAY)。たとえば次の場合です。

- `video` 要素または `audio` 要素内の `source` 要素のうち、選択されなかったもの
- 有効になっていない `track` 要素
- 遅延読み込みなどにより、まだ取得していない `img` 要素、`video` 要素、`audio` 要素

:::note

拡張機能として実装する検証者には、ユーザーエージェントが対象要素のために取得した応答を、ブラウザを問わず利用できる手段がありません。また、HTTP キャッシュだけを参照する [Fetch Standard](https://fetch.spec.whatwg.org/#concept-request-cache-mode) の `only-if-cached` は same-origin モードのリクエストでしか使えないため、別オリジンのリソースについて取得をキャッシュに限ることもできません。

改めて取得する場合、その応答が、ユーザーエージェントが表示しているリソースと同一であるとは限りません。検証者は、ユーザーエージェントが取得した応答を利用できるようになった場合、それを用いることで、表示しているリソースそのものを検証できます。

:::

## 設定方法

検証対象の HTML 要素は、次のいずれかの方法で特定できるようにします。

- `cssSelector` プロパティを使用する場合: 検証対象リソースを参照する HTML 要素リストにマッチする CSS セレクターを `cssSelector` プロパティに指定します。
- `cssSelector` プロパティを使用しない場合: `integrity` プロパティと同じ値を HTML 要素の `integrity` 属性に指定します。

### 例

#### `cssSelector` プロパティで要素を特定する場合

picture 要素内の img 要素を `cssSelector` プロパティで参照する場合の具体例を次に示します。img 要素の `currentSrc` は、source 要素と img 要素の候補からユーザーエージェントが選択したものになるため、`integrity` プロパティには選択されうるすべてのリソースのハッシュ値を含めます。

External Resource Integrity:

```json
{
  "type": "ExternalResourceTargetIntegrity",
  "cssSelector": "#hero-image",
  "integrity": "sha256-t7WZSGxDdqGvGg/FLw6wk9KFQy5StT1MquCf/htwjBo= sha256-4HLmAAYVRClrk+eCIrI1Rlf5/IKK0+wGoYjRs9vzl7U="
}
```

このとき Web ページの HTML の img 要素に、次のように CSS セレクターがマッチするようにします。

```html
<picture>
  <source srcset="image.jpg" media="(min-width: 400px)" />
  <img id="hero-image" src="https://cdn.example.com/image.jpg" />
</picture>
```

video 要素を `cssSelector` プロパティで参照する場合の具体例を次に示します。

External Resource Integrity:

```json
[
  {
    "type": "ExternalResourceTargetIntegrity",
    "cssSelector": "#product-video",
    "integrity": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w= sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
  },
  {
    "type": "ExternalResourceTargetIntegrity",
    "cssSelector": "#product-video-mp4",
    "integrity": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w="
  },
  {
    "type": "ExternalResourceTargetIntegrity",
    "cssSelector": "#product-video-webm",
    "integrity": "sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
  }
]
```

このとき Web ページの HTML の video 要素と source 要素に、次のように CSS セレクターがマッチするようにします。

```html
<video id="product-video" poster="https://cdn.example.com/poster.jpg">
  <source
    id="product-video-mp4"
    src="https://cdn.example.com/video.mp4"
    type="video/mp4"
  />
  <source
    id="product-video-webm"
    src="https://cdn.example.com/video.webm"
    type="video/webm"
  />
</video>
```

同じリソースを参照する複数の要素をひとつの External Resource Integrity で参照する場合の具体例を次に示します。

External Resource Integrity:

```json
{
  "type": "ExternalResourceTargetIntegrity",
  "cssSelector": ".site-logo",
  "integrity": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w="
}
```

このとき Web ページの HTML の img 要素に、次のように CSS セレクターがマッチするようにします。`.site-logo` は 2 つの img 要素にマッチするため、そのどちらも `integrity` プロパティと一致しなければなりません (MUST)。

```html
<header>
  <img class="site-logo" src="https://cdn.example.com/logo.png" />
</header>
<footer>
  <img class="site-logo" src="https://cdn.example.com/logo.png" />
</footer>
```

#### `integrity` 属性で要素を特定する場合

picture 要素内の img 要素を External Resource Integrity から参照する場合の具体例を次に示します。

External Resource Integrity:

```json
{
  "type": "ExternalResourceTargetIntegrity",
  "integrity": "sha256-t7WZSGxDdqGvGg/FLw6wk9KFQy5StT1MquCf/htwjBo= sha256-4HLmAAYVRClrk+eCIrI1Rlf5/IKK0+wGoYjRs9vzl7U="
}
```

このとき Web ページの HTML の img 要素に次のように `integrity` 属性を付与します。

```html
<picture>
  <source srcset="image.jpg" media="(min-width: 400px)" />
  <img
    src="https://cdn.example.com/image.jpg"
    integrity="sha256-t7WZSGxDdqGvGg/FLw6wk9KFQy5StT1MquCf/htwjBo= sha256-4HLmAAYVRClrk+eCIrI1Rlf5/IKK0+wGoYjRs9vzl7U="
  />
</picture>
```

video 要素を External Resource Integrity から参照する場合の具体例を次に示します。

External Resource Integrity:

```json
[
  {
    "type": "ExternalResourceTargetIntegrity",
    "integrity": "sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w= sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
  },
  {
    "type": "ExternalResourceTargetIntegrity",
    "integrity": "sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
  }
]
```

このとき Web ページの HTML の source 要素と video 要素に次のように `integrity` 属性を付与します。

```html
<video
  integrity="sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w= sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
  poster="https://cdn.example.com/poster.jpg"
>
  <source
    src="https://cdn.example.com/video.mp4"
    integrity="sha256-OYP9B9EPFBi1vs0dUqOhSbHmtP+ZSTsUv2/OjSzWK0w="
    type="video/mp4"
  />
  <source
    src="https://cdn.example.com/video.webm"
    integrity="sha256-zc3KMRPJkbv6p7sOq5Di/CNe+4XyqBBuiKjzP3A3NP0="
    type="video/webm"
  />
</video>
```

## 検証プロセス

1. External Resource Integrity に対応する HTML 要素を検索します。
   - `cssSelector` プロパティがある場合、`cssSelector` プロパティの CSS セレクターで指定した要素を検索します。対象の要素は、そのページの `document` のルート要素 (例えば、 HTML 文書の場合は `<html>` 要素) から、`querySelectorAll()` メソッドを使用して検索します。
     - `cssSelector` プロパティの構文エラーがある場合、検証失敗として扱うことがあります。(例: [`DOMException`](https://developer.mozilla.org/en-US/docs/Web/API/DOMException) `SyntaxError`)
   - `cssSelector` プロパティがない場合、`integrity` プロパティと同じ値の `integrity` 属性を持つ要素を[規定した方法](#how-to-identify-element-location)で検索します。
   - 要素が1つも見つからない場合、検証失敗として扱うことがあります。
2. 手順1に該当したすべての要素に対応するリソースを取得します。
   - [対象要素](#target-elements)の表にない要素は、リソースを取得せず検証対象から除きます。除いた結果、要素が1つも残らない場合、検証失敗として扱うことがあります。
   - リソースは、[リソースの取得](#resource-fetching)にしたがい、[対象要素](#target-elements)の表に示す URL から[取得](https://fetch.spec.whatwg.org/)します。
   - ネットワークエラーが発生した場合、検証失敗として扱うことがあります。(例: [`TypeError`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypeError) `Failed to fetch.` など)
3. 手順2で取得したそれぞれのリソースと `integrity` プロパティを [SRI セクション 3.3.5](https://www.w3.org/TR/SRI/#does-response-match-metadatalist) に規定されている方法で検証します。
   - サポートしていないハッシュアルゴリズムの場合、検証失敗として扱うことがあります。

## 要素位置特定方法 {#how-to-identify-element-location}

`cssSelector` プロパティの有無に応じて次のように要素を特定します。

- `cssSelector` プロパティがある場合: `cssSelector` プロパティの CSS セレクターで指定した要素を検索します。
- `cssSelector` プロパティがない場合: `integrity` プロパティと同じ値を HTML 要素の `integrity` 属性に対し完全一致で検索します。

:::info

`cssSelector` プロパティがなく次の場合には、`integrity` プロパティと HTML 要素の `integrity` 属性値の両者が同じ値になるように注意する必要があります。

- `integrity` プロパティの値が 2 件以上の SRI ハッシュである
- HTML 要素の `integrity` 属性値に読みやすさのために空白文字または改行文字を使用している

:::

## 参考文献

- [W3C Subresource Integrity](https://www.w3.org/TR/SRI/)
- [webappsec-subresource-integrity/signature-based-restrictions-explainer.markdown at main · w3c/webappsec-subresource-integrity](https://github.com/w3c/webappsec-subresource-integrity/blob/main/signature-based-restrictions-explainer.markdown)
- [Content Security Policy Level 3](https://w3c.github.io/webappsec-csp/)
- [Apply subresource integrity to `<img>` tags · Issue #113 · w3c/webappsec-subresource-integrity](https://github.com/w3c/webappsec-subresource-integrity/issues/113)
- [integrity for downloads · Issue #68 · w3c/webappsec-subresource-integrity](https://github.com/w3c/webappsec-subresource-integrity/issues/68)
- [SRI: Integrity enforcement on downloads · Issue #497 · w3c/webappsec](https://github.com/w3c/webappsec/issues/497)
- [\[SRI\] Support signatures/asymm key · Issue #449 · w3c/webappsec](https://github.com/w3c/webappsec/issues/449)
- [Consideration: Allow integrity-check based on signature instead of actual hash · Issue #85 · w3c/webappsec-subresource-integrity](https://github.com/w3c/webappsec-subresource-integrity/issues/85)
