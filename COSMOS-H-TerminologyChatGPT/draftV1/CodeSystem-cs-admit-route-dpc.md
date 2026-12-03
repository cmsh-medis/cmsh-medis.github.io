# 52 入院経路：DPC 入院経路 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **52 入院経路：DPC 入院経路**

## CodeSystem: 52 入院経路：DPC 入院経路 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admit-route-dpc | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAdmitRouteDpcCS |

 
説明自由文：DPC 入院経路 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026年度・2026-03-25版 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-admit-route-dpc",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admit-route-dpc",
  "name" : "CosmosHAdmitRouteDpcCS",
  "title" : "52 入院経路：DPC 入院経路",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DPC 入院経路\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 6,
  "concept" : [{
    "code" : "0",
    "display" : "院内の他病棟からの転棟"
  },
  {
    "code" : "1",
    "display" : "家庭からの入院"
  },
  {
    "code" : "4",
    "display" : "他の病院・診療所の病棟からの転院"
  },
  {
    "code" : "5",
    "display" : "介護施設・福祉施設に入所中"
  },
  {
    "code" : "8",
    "display" : "院内で出生"
  },
  {
    "code" : "9",
    "display" : "その他"
  }]
}

```
