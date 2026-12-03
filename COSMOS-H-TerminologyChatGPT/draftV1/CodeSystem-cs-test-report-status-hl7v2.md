# 64 検査報告状態：v2 RESULT STATUS - OBR - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **64 検査報告状態：v2 RESULT STATUS - OBR**

## CodeSystem: 64 検査報告状態：v2 RESULT STATUS - OBR (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-report-status-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHTestReportStatusHl7v2CS |

 
説明自由文：v2 RESULT STATUS - OBR 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0123 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0123 ( RESULT STATUS - OBR) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0123/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-test-report-status-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-report-status-hl7v2",
  "name" : "CosmosHTestReportStatusHl7v2CS",
  "title" : "64 検査報告状態：v2 RESULT STATUS - OBR",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 RESULT STATUS - OBR\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0123\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0123 ( RESULT STATUS - OBR)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0123/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 13,
  "concept" : [{
    "code" : "A",
    "display" : "Some, but not all, results available"
  },
  {
    "code" : "C",
    "display" : "Corrected, final"
  },
  {
    "code" : "F",
    "display" : "Final results"
  },
  {
    "code" : "I",
    "display" : "No results available; specimen received, procedure incomplete"
  },
  {
    "code" : "M",
    "display" : "Corrected, not final"
  },
  {
    "code" : "N",
    "display" : "Procedure completed, results pending"
  },
  {
    "code" : "O",
    "display" : "Order received; specimen not yet received"
  },
  {
    "code" : "P",
    "display" : "Preliminary"
  },
  {
    "code" : "R",
    "display" : "Results stored; not yet verified"
  },
  {
    "code" : "S",
    "display" : "No results available; procedure scheduled, but not done"
  },
  {
    "code" : "X",
    "display" : "No results available; Order canceled"
  },
  {
    "code" : "Y",
    "display" : "No order on record for this test"
  },
  {
    "code" : "Z",
    "display" : "No record of this patient"
  }]
}

```
