# 03 使用言語：urn:ietf:bcp:47 Lanuage CodeSystem - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **03 使用言語：urn:ietf:bcp:47 Lanuage CodeSystem**

## CodeSystem: 03 使用言語：urn:ietf:bcp:47 Lanuage CodeSystem (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-language-bcp47 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHLanguageBcp47CS |

 
説明自由文：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。 
コード体系URI：urn:ietf:bcp:47 
出典の版・時点：2.0.1 
収載範囲：urn:ietf:bcp:47 Lanuage CodeSystem content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会 
備考情報：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-language-bcp47",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-language-bcp47",
  "name" : "CosmosHLanguageBcp47CS",
  "title" : "03 使用言語：urn:ietf:bcp:47 Lanuage CodeSystem",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。\n\nコード体系URI：urn:ietf:bcp:47\n\n出典の版・時点：2.0.1\n\n収載範囲：urn:ietf:bcp:47 Lanuage CodeSystem\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI)  一般社団法人日本医療情報学会\n\n備考情報：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 57,
  "concept" : [{
    "code" : "ar",
    "display" : "Arabic"
  },
  {
    "code" : "bn",
    "display" : "Bengali"
  },
  {
    "code" : "cs",
    "display" : "Czech"
  },
  {
    "code" : "da",
    "display" : "Danish"
  },
  {
    "code" : "de",
    "display" : "German"
  },
  {
    "code" : "de-AT",
    "display" : "German (Austria)"
  },
  {
    "code" : "de-CH",
    "display" : "German (Switzerland)"
  },
  {
    "code" : "de-DE",
    "display" : "German (Germany)"
  },
  {
    "code" : "el",
    "display" : "Greek"
  },
  {
    "code" : "en",
    "display" : "English"
  },
  {
    "code" : "en-AU",
    "display" : "English (Australia)"
  },
  {
    "code" : "en-CA",
    "display" : "English (Canada)"
  },
  {
    "code" : "en-GB",
    "display" : "English (Great Britain)"
  },
  {
    "code" : "en-IN",
    "display" : "English (India)"
  },
  {
    "code" : "en-NZ",
    "display" : "English (New Zeland)"
  },
  {
    "code" : "en-SG",
    "display" : "English (Singapore)"
  },
  {
    "code" : "en-US",
    "display" : "English (United States)"
  },
  {
    "code" : "es",
    "display" : "Spanish"
  },
  {
    "code" : "es-AR",
    "display" : "Spanish (Argentina)"
  },
  {
    "code" : "es-ES",
    "display" : "Spanish (Spain)"
  },
  {
    "code" : "es-UY",
    "display" : "Spanish (Uruguay)"
  },
  {
    "code" : "fi",
    "display" : "Finnish"
  },
  {
    "code" : "fr",
    "display" : "French"
  },
  {
    "code" : "fr-BE",
    "display" : "French (Belgium)"
  },
  {
    "code" : "fr-CH",
    "display" : "French (Switzerland)"
  },
  {
    "code" : "fr-FR",
    "display" : "French (France)"
  },
  {
    "code" : "fy",
    "display" : "Frysian"
  },
  {
    "code" : "fy-NL",
    "display" : "Frysian (Netherlands)"
  },
  {
    "code" : "hi",
    "display" : "Hindi"
  },
  {
    "code" : "hr",
    "display" : "Croatian"
  },
  {
    "code" : "it",
    "display" : "Italian"
  },
  {
    "code" : "it-CH",
    "display" : "Italian (Switzerland)"
  },
  {
    "code" : "it-IT",
    "display" : "Italian (Italy)"
  },
  {
    "code" : "ja",
    "display" : "Japanese"
  },
  {
    "code" : "ja-JP",
    "display" : "Japanese(Japan)"
  },
  {
    "code" : "ko",
    "display" : "Korean"
  },
  {
    "code" : "nl",
    "display" : "Dutch"
  },
  {
    "code" : "nl-BE",
    "display" : "Dutch (Belgium)"
  },
  {
    "code" : "nl-NL",
    "display" : "Dutch (Netherlands)"
  },
  {
    "code" : "no",
    "display" : "Norwegian"
  },
  {
    "code" : "no-NO",
    "display" : "Norwegian (Norway)"
  },
  {
    "code" : "pa",
    "display" : "Punjabi"
  },
  {
    "code" : "pl",
    "display" : "Polish"
  },
  {
    "code" : "pt",
    "display" : "Portuguese"
  },
  {
    "code" : "pt-BR",
    "display" : "Portuguese (Brazil)"
  },
  {
    "code" : "ru",
    "display" : "Russian"
  },
  {
    "code" : "ru-RU",
    "display" : "Russian (Russia)"
  },
  {
    "code" : "sr",
    "display" : "Serbian"
  },
  {
    "code" : "sr-RS",
    "display" : "Serbian (Serbia)"
  },
  {
    "code" : "sv",
    "display" : "Swedish"
  },
  {
    "code" : "sv-SE",
    "display" : "Swedish (Sweden)"
  },
  {
    "code" : "te",
    "display" : "Telegu"
  },
  {
    "code" : "zh",
    "display" : "Chinese"
  },
  {
    "code" : "zh-CN",
    "display" : "Chinese (China)"
  },
  {
    "code" : "zh-HK",
    "display" : "Chinese (Hong Kong)"
  },
  {
    "code" : "zh-SG",
    "display" : "Chinese (Singapore)"
  },
  {
    "code" : "zh-TW",
    "display" : "Chinese (Taiwan)"
  }]
}

```
