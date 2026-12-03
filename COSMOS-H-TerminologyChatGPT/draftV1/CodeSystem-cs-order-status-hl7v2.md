# 60 オーダステータス：v2 ORDER STATUS - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **60 オーダステータス：v2 ORDER STATUS**

## CodeSystem: 60 オーダステータス：v2 ORDER STATUS (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-status-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHOrderStatusHl7v2CS |

 
説明自由文：v2 ORDER STATUS 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0038 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0038 ( ORDER STATUS) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0038/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-order-status-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-status-hl7v2",
  "name" : "CosmosHOrderStatusHl7v2CS",
  "title" : "60 オーダステータス：v2 ORDER STATUS",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 ORDER STATUS\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0038\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0038 ( ORDER STATUS)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0038/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 9,
  "concept" : [{
    "code" : "A",
    "display" : "Some, but not all, results available"
  },
  {
    "code" : "CA",
    "display" : "Order was canceled"
  },
  {
    "code" : "CM",
    "display" : "Order is completed"
  },
  {
    "code" : "DC",
    "display" : "Order was discontinued"
  },
  {
    "code" : "ER",
    "display" : "Error, order not found"
  },
  {
    "code" : "HD",
    "display" : "Order is on hold"
  },
  {
    "code" : "IP",
    "display" : "In process, unspecified"
  },
  {
    "code" : "RP",
    "display" : "Order has been replaced"
  },
  {
    "code" : "SC",
    "display" : "In process, scheduled"
  }]
}

```
