---
sidebar_position: 2
original: https://github.com/originator-profile/docs.originator-profile.org/blob/732cd0b/docs/toolkit/sign.md
---

# Sign

[Sign](https://playground.originator-profile.org/app/sign) is a tool for issuing [Content Attestations (CAs)](/opb/ca/) and [Site Profiles (SPs)](/opb/site-profile) in Originator Profile.
For instructions on how to deploy the issued CAs and SPs, see [Content Attestation Setup](../tutorial/cas-setup-guide.md) and [Site Profile Setup](../tutorial/sp-setup-guide.md).

- CA: Signed data that identifies the publisher of content (such as articles and advertisements) and indicates that the content has not been tampered with
- SP: Data deployed on a website that provides information about the website and its operating organization

:::note

If you are new to Originator Profile, start with [Getting Started](../getting-started.md) or the [Originator Profile (OP) Implementation Guide](../tutorial/index.mdx).

:::

## How to Use Sign

### User Interface Overview

![](../assets/sign.png)

The Sign interface is organized as follows:

- The left side of the screen contains the input form, and the right side displays the output (issuance results).
- The "Sign" button is enabled when all required fields have been filled in and validation has passed.
- If prompted for Basic authentication when clicking the "Sign" button, enter the [Playground](https://playground.originator-profile.org/#description/playgroundoriginator-profileorg) credentials.
- Copy the generated JWT and use it as described in the corresponding setup guide.

### Content Attestation Tab

The Content Attestation tab allows you to issue CAs. For the specifications of each field, see the [Content Attestation (CA) Data Model](/opb/ca/#properties).  
The following two modes are available for different use cases.

#### Playground Mode

Playground mode is a testing environment.
You can test CA issuance using the Playground environment.  
This mode is active when the "CA Server Settings" checkbox is unchecked (the default setting).

:::note

CAs issued in Playground mode cannot be used in production environments. For details, see the [Playground Guide](../playground.md).

:::

#### CA Server Mode

CA Server mode is intended for production use.
CAs are issued using a CA Server in the production environment.  
Select the "CA Server Settings" checkbox and fill in all of the following fields. The "Sign" button remains disabled if any required field is missing.

| Field  | Description                                                                                                                                                                                                                                                       | Example           |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| issuer | Enter the [OP ID](../opb/op-id.md) of the CA issuer.                                                                                                                                                                                                              | `dns:example.com` |
| ccsp   | The value of ccspConfig. For details on ccspConfig and how to create it, see [CA Client](https://www.npmjs.com/package/@originator-profile/ca-client). **Caution:** This value contains secrets and is transmitted to the Playground server. Handle it with care. | `CCSP:eyJ...`     |

:::note

When using a CA Server in a production environment, see the [Originator Profile (OP) Implementation Guide](../tutorial/index.mdx).

:::

#### Field Input and JSON Input

The input form supports both **field input** and **JSON input**.
The available fields vary depending on the selected **CA Type** (such as `Article`). For detailed specifications of each property, see the [CA Type documentation](../opb/ca-model/index.mdx) and the following pages for each CA Type.
The tables below indicate whether each field is REQUIRED or OPTIONAL. However, these requirements may vary depending on the CA Type. Always follow the specifications on the corresponding CA Type page.

- `Advertorial`: [Content Attestation of Advertorial](../opb/ca-model/advertorial.md)
- `Article`: [Content Attestation of Article Type](../opb/ca-model/article.md)
- `Audio`: [Content Attestation of Audio](../opb/ca-model/audio.md)
- `Document`: [Content Attestation of Document](../opb/ca-model/document.md)
- `Image`: [Content Attestation of Image](../opb/ca-model/image.md)
- `OnlineAd`: [Content Attestation of Online Ad Type](../opb/ca-model/online-ad.md)
- `Video`: [Content Attestation of Video](../opb/ca-model/video.md)

##### Common Fields

| Field           | Property                 | Description                                                                                                                                                                                                                                                                                    | Example                                               |
| --------------- | ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Language        | `@language`              | **SHOULD.** Enter the language used. This is not a top-level property but a value included at the end of `@context`.                                                                                                                                                                           | `en-US`                                               |
| Issuer          | `issuer`                 | **REQUIRED.** Enter the [OP ID](../opb/op-id.md) of the CA issuer.                                                                                                                                                                                                                             | `dns:example.com`                                     |
| Publication URL | `allowedUrl`             | **REQUIRED.** Enter the URL of the page on which the content covered by the CA is published (`*` can be used in URL Pattern format). Multiple values can be specified, separated by commas.                                                                                                    | `https://example.com/*`                               |
| CA ID           | `credentialSubject.id`   | **OPTIONAL.** Specify a CA ID to update an existing CA. Do not specify a CA ID when issuing a new CA. If omitted, a CA ID is generated automatically.                                                                                                                                          | `urn:uuid:78550fa7-f846-4e0f-ad5c-8d34461cb95b`       |
| CA Type         | `credentialSubject.type` | **REQUIRED.** Select the CA Type. The available input fields vary depending on the selected CA Type.                                                                                                                                                                                           | `Article`                                             |
| Target Type     | `target.type`            | **REQUIRED.** Select the Content Integrity Type. For guidance on selecting the appropriate type, see [Content Integrity Descriptor](../opb/content-integrity-descriptor/index.mdx) and [Content and HTML Elements Subject to Verification](../tutorial/ca-target.md).                          | `TextTargetIntegrity`                                 |
| CSS Selector    | `target.cssSelector`     | **REQUIRED.** **OPTIONAL** for `ExternalResourceTargetIntegrity`. Enter the CSS selector that identifies the target element. For details on CSS selectors, see the [CSS Selectors section of Content and HTML Elements Subject to Verification](../tutorial/ca-target.md#about-css-selectors). | `#main`                                               |
| Content         | `target.content`         | **REQUIRED.** May be omitted if `target.integrity` is specified. Enter the target content data. If this field is provided without an integrity value, the integrity value is automatically calculated from the data entered in this field.                                                     | `data:text/html,<div id="main">Hello, world!</div>`   |
| Integrity       | `target.integrity`       | **OPTIONAL.** Enter the integrity value of the target content. For details on integrity values, see [Content and HTML Elements Subject to Verification](../tutorial/ca-target.md#about-integrity-1).                                                                                           | `sha256-GtNUUolQVlwIkQU9JknWkwkhfdiVmHr/BOnLFFHC5jI=` |

##### CA Type-Specific Fields (credentialSubject)

The following fields are displayed and made available depending on the selected CA Type. All properties are under `credentialSubject`.

| Field                            | Applicable CA Types                                                         | Property                         | Description                                                                                                                                                                 | Example                                                                   |
| -------------------------------- | --------------------------------------------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Headline                         | `Article`, `Advertorial`                                                    | `headline`                       | **REQUIRED.** Enter the article headline.                                                                                                                                   | `<Article headline>`                                                      |
| Description                      | `Article`, `Advertorial`, `OnlineAd`, `Audio`, `Image`, `Document`, `Video` | `description`                    | **REQUIRED.** Enter a description of the content.                                                                                                                           | `<Content description>`                                                   |
| Image URL                        | `Article`, `Advertorial`, `OnlineAd`, `Audio`, `Image`, `Document`, `Video` | `image.id`                       | **OPTIONAL.** Enter the URL of the content thumbnail image.                                                                                                                 | `https://media.example.com/image.png`                                     |
| Image digestSRI                  | `Article`, `Advertorial`, `OnlineAd`, `Audio`, `Image`, `Document`, `Video` | `image.digestSRI`                | **OPTIONAL.** **REQUIRED** if an image URL is specified. Enter the hash value used to ensure image integrity. If omitted, it is calculated automatically.                   | `sha256-WNn1owxcJX6uwrNFOhPX+npz4j46s3a1cExjX5wWVxw=`                     |
| Genre                            | `Article`, `Advertorial`, `OnlineAd`, `Audio`, `Image`, `Document`, `Video` | `genre`                          | **OPTIONAL.** Enter the genre.                                                                                                                                              | `Arts & Entertainment`                                                    |
| Author Name                      | `Article`, `Advertorial`                                                    | `author`                         | **OPTIONAL.** Enter the author's name. Multiple values can be specified, separated by commas.                                                                               | `John Doe`                                                                |
| Editor Name                      | `Article`, `Advertorial`                                                    | `editor`                         | **OPTIONAL.** Enter the editor's name. Multiple values can be specified, separated by commas.                                                                               | `Jane Smith`                                                              |
| Publication Date and Time        | `Article`, `Advertorial`                                                    | `datePublished`                  | **OPTIONAL.** Enter the publication date and time in the format specified by the [`dateTimeStamp` datatype](../opb/context.md#the-datetimestamp-datatype).                  | `2023-07-04T19:14:00Z`                                                    |
| Modification Date and Time       | `Article`, `Advertorial`, `Audio`, `Image`, `Document`, `Video`             | `dateModified`                   | **OPTIONAL.** Enter the modification date and time in the format specified by the [`dateTimeStamp` datatype](../opb/context.md#the-datetimestamp-datatype).                 | `2023-07-04T19:14:00Z`                                                    |
| Ad Title or Title                | `OnlineAd`, `Audio`, `Image`, `Document`, `Video`                           | `name`                           | **REQUIRED.** Enter the title of the content.                                                                                                                               | `<Ad title>`                                                              |
| Landing Page URL                 | `OnlineAd`                                                                  | `landingPageUrl`                 | **OPTIONAL.** Enter the URL of the landing page.                                                                                                                            | `https://advertiser.example.com`                                          |
| Ad Reporting Contact URL         | `OnlineAd`                                                                  | `adReportContact.id`             | **OPTIONAL.** Enter the URL of the contact point for reporting the ad.                                                                                                      | `https://ad.example.com/contact`                                          |
| Ad Reporting Contact Name        | `OnlineAd`                                                                  | `adReportContact.name`           | **OPTIONAL.** Enter the name of the contact point for reporting the ad.                                                                                                     | `Ad Reporting Contact`                                                    |
| Ad Review Guidelines URL         | `OnlineAd`                                                                  | `adReviewGuidelines.id`          | **OPTIONAL.** Enter the URL of the ad review guidelines.                                                                                                                    | `https://ad.example.com/guidelines`                                       |
| Ad Review Guidelines Name        | `OnlineAd`                                                                  | `adReviewGuidelines.name`        | **OPTIONAL.** Enter the name of the ad review guidelines.                                                                                                                   | `Ad Review Guidelines`                                                    |
| Targeting Policy URL             | `OnlineAd`                                                                  | `targetingPolicy.id`             | **OPTIONAL.** Enter the URL of the targeting policy.                                                                                                                        | `https://ad.example.com/targeting`                                        |
| Targeting Policy Name            | `OnlineAd`                                                                  | `targetingPolicy.name`           | **OPTIONAL.** Enter the name of the targeting policy.                                                                                                                       | `Targeting Policy`                                                        |
| Ad Data Handling Policy URL      | `OnlineAd`                                                                  | `adDataHandlingPolicy.id`        | **OPTIONAL.** Enter the URL of the explanation of how information related to ad delivery is handled.                                                                        | `https://ad.example.com/datahandling`                                     |
| Ad Data Handling Policy Name     | `OnlineAd`                                                                  | `adDataHandlingPolicy.name`      | **OPTIONAL.** Enter the name of the explanation of how information related to ad delivery is handled.                                                                       | `Ad Data Handling Policy`                                                 |
| Ad Display Rationale Page URL    | `OnlineAd`                                                                  | `adDisplayRationale.page.id`     | **OPTIONAL.** Enter the URL of the page explaining why the ad is displayed.                                                                                                 | `https://ad.example.com/rationale`                                        |
| Ad Display Rationale Page Name   | `OnlineAd`                                                                  | `adDisplayRationale.page.name`   | **OPTIONAL.** Enter the name of the page explaining why the ad is displayed.                                                                                                | `Why This Ad Is Displayed`                                                |
| Ad Display Rationale Description | `OnlineAd`                                                                  | `adDisplayRationale.description` | **OPTIONAL.** Enter the reason why the ad is displayed.                                                                                                                     | `Because it is highly relevant to the content you are currently viewing.` |
| Sponsor Name                     | `Advertorial`                                                               | `sponsor`                        | **OPTIONAL.** Enter the sponsor's name. Multiple values can be specified, separated by commas.                                                                              | `<Sponsor name>`                                                          |
| Creation Date and Time           | `Audio`, `Image`, `Document`, `Video`                                       | `dateCreated`                    | **OPTIONAL.** Enter the date and time when the content was created in the format specified by the [`dateTimeStamp` datatype](../opb/context.md#the-datetimestamp-datatype). | `2023-07-04T19:14:00Z`                                                    |
| Creator Name                     | `Audio`, `Image`, `Document`, `Video`                                       | `creator`                        | **OPTIONAL.** Enter the name of the content creator.                                                                                                                        | `Hanako Yamada`                                                           |
| Encoding Format                  | `Audio`, `Image`, `Document`, `Video`                                       | `encodingFormat`                 | **OPTIONAL.** Enter the encoding format of the content.                                                                                                                     | `video/mp4`                                                               |

:::info[Caution]

For `OnlineAd`, the `name`, `description`, and `image` properties are individually OPTIONAL, but at least one of these three properties MUST be included.

:::

### Site Profile Tab

The Site Profile tab allows you to issue SPs. For the specifications of each field, see the [Website Profile (WSP) Data Model](/opb/website-profile/#properties) and [Site Profile (SP)](/opb/site-profile/).

:::note

The Site Profile tab supports SP issuance only in the Playground environment. Therefore, SPs issued using this tab cannot be used in production environments. For details, see the [Playground Guide](../playground.md).
To issue SPs for production use, see [Site Profile Setup](../tutorial/sp-setup-guide.md).

:::

#### Field Input and JSON Input

The input form supports both **field input** and **JSON input**.
For detailed specifications of each property, see the [Website Profile (WSP) Data Model](/opb/website-profile/#properties) and [Site Profile (SP)](/opb/site-profile/).

##### Website Profile Fields

| Field              | Property                            | Description                                                                                                          | Example                                               |
| ------------------ | ----------------------------------- | -------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| Issuer             | `issuer`                            | **REQUIRED.** Enter the [OP ID](../opb/op-id.md) of the organization that owns the website.                          | `dns:example.com`                                     |
| Website URL        | `credentialSubject.id`              | **REQUIRED.** Enter the URL of the website.                                                                          | `https://example.com`                                 |
| Publication Origin | `credentialSubject.allowedOrigin`   | **REQUIRED.** Enter the origin where the SP is deployed. Multiple values can be specified, separated by commas.      | `https://example.com`                                 |
| Language           | `@language`                         | **SHOULD.** Enter the language used. This is not a top-level property but a value included at the end of `@context`. | `en-US`                                               |
| Website Name       | `credentialSubject.name`            | **REQUIRED.** Enter the name of the website.                                                                         | `Sample Website`                                      |
| Description        | `credentialSubject.description`     | **OPTIONAL.** Enter a description of the website.                                                                    | `<Website description>`                               |
| Image URL          | `credentialSubject.image.id`        | **OPTIONAL.** Enter the URL of the website thumbnail image.                                                          | `https://media.example.com/image.png`                 |
| Image digestSRI    | `credentialSubject.image.digestSRI` | **OPTIONAL.** **REQUIRED** if an image URL is specified. Enter the hash value used to ensure image integrity.        | `sha256-Upwn7gYMuRmJlD1ZivHk876vXHzokXrwXj50VgfnMnY=` |

##### Originator Profile Set Fields

For the Core Profile, Profile Annotation, and Web Media Profile used in the Originator Profile Set, use the values documented in the [Playground `/sp` endpoint](https://playground.originator-profile.org/#tag/sp).

| Field               | Property      | Description                                                               | Example  |
| ------------------- | ------------- | ------------------------------------------------------------------------- | -------- |
| Core Profile        | `core`        | **REQUIRED.** Enter the [Core Profile](../opb/cp.md).                     | `eyJ...` |
| Profile Annotations | `annotations` | **OPTIONAL.** Enter the [Profile Annotation](../opb/pa.md).               | `eyJ...` |
| Web Media Profile   | `media`       | **OPTIONAL.** Enter the [Web Media Profile](../opb/web-media-profile.md). | `eyJ...` |

### Import Functionality

You can import previously issued (signed) CAs or SPs using the "Import" button in the upper-right corner of the Content Attestation and Site Profile tabs.

1. Click the "Import" button to open the dialog.
2. Paste the data into the dialog in the following format:

- **Content Attestation tab:** A JWT string (e.g., `eyJ...`).
  When copying from the Playground output format (`["eyJ..."]`), paste only the JWT string, without the surrounding array brackets or quotation marks.
- **Site Profile tab:** JSON (e.g., `{"originators": [...], "sites": ["eyJ...", ...]}`).

3. Click the "Import" button to populate the input form, allowing you to edit the content again.

:::note

When an existing CA or SP is imported, the existing `integrity` and `CA ID` values are retained for editing.
If you modify `Content`, clear or update the `integrity` value as necessary to avoid signing the modified content with an outdated integrity value.
Also, note that retaining the `CA ID` causes the issuance to be treated as an update rather than a new issuance.

:::
