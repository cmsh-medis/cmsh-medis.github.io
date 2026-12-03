# 61 スケジューリング・事前準備状態：v2 Filler Status Codes - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **61 スケジューリング・事前準備状態：v2 Filler Status Codes**

## CodeSystem: 61 スケジューリング・事前準備状態：v2 Filler Status Codes (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-scheduling-filler-status-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHSchedulingFillerStatusHl7v2CS |

 
説明自由文：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0278 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0278 ( Filler Status Codes) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0278/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-scheduling-filler-status-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-scheduling-filler-status-hl7v2",
  "name" : "CosmosHSchedulingFillerStatusHl7v2CS",
  "title" : "61 スケジューリング・事前準備状態：v2 Filler Status Codes",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0278\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0278 ( Filler Status Codes)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0278/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 12,
  "concept" : [{
    "code" : "Blocked",
    "display" : "Blocked"
  },
  {
    "code" : "Booked",
    "display" : "Booked"
  },
  {
    "code" : "Cancelled",
    "display" : "Cancelled"
  },
  {
    "code" : "Complete",
    "display" : "Complete"
  },
  {
    "code" : "DC",
    "display" : "Discontinued"
  },
  {
    "code" : "Deleted",
    "display" : "Deleted"
  },
  {
    "code" : "Discontinued",
    "display" : "Discontinued"
  },
  {
    "code" : "Noshow",
    "display" : "Noshow"
  },
  {
    "code" : "Overbook",
    "display" : "Overbook"
  },
  {
    "code" : "Pending",
    "display" : "Pending"
  },
  {
    "code" : "Started",
    "display" : "Started"
  },
  {
    "code" : "Waitlist",
    "display" : "Waitlist"
  }]
}

```
