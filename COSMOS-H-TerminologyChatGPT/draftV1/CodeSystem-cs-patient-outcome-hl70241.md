# 22 転帰区分：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **22 転帰区分：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem**

## CodeSystem: 22 転帰区分：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-patient-outcome-hl70241 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHPatientOutcomeHl70241CS |

 
説明自由文：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem 
コード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/HL70241 
出典の版・時点：1.0.0 
収載範囲：HL7表0241-Patient Outcome コードシステム content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：Copyright HL7 Japan (出典：HL7-0241) 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-patient-outcome-hl70241",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-patient-outcome-hl70241",
  "name" : "CosmosHPatientOutcomeHl70241CS",
  "title" : "22 転帰区分：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/HL70241\n\n出典の版・時点：1.0.0\n\n収載範囲：HL7表0241-Patient Outcome コードシステム\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright HL7 Japan (出典：HL7-0241)\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "D",
    "display" : "死亡"
  },
  {
    "code" : "R",
    "display" : "回復"
  },
  {
    "code" : "N",
    "display" : "回復せず／変わらない"
  },
  {
    "code" : "W",
    "display" : "悪化"
  },
  {
    "code" : "S",
    "display" : "後遺症"
  },
  {
    "code" : "F",
    "display" : "完全に回復した"
  },
  {
    "code" : "U",
    "display" : "未知"
  }]
}

```
