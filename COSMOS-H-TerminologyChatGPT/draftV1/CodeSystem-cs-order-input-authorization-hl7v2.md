# 58 オーダ入力形態区分：v2 Authorization Mode - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **58 オーダ入力形態区分：v2 Authorization Mode**

## CodeSystem: 58 オーダ入力形態区分：v2 Authorization Mode (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-input-authorization-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHOrderInputAuthorizationHl7v2CS |

 
説明自由文：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0483 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0483 ( Authorization Mode) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0483/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-order-input-authorization-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-input-authorization-hl7v2",
  "name" : "CosmosHOrderInputAuthorizationHl7v2CS",
  "title" : "58 オーダ入力形態区分：v2 Authorization Mode",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0483\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0483 ( Authorization Mode)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0483/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 10,
  "concept" : [{
    "code" : "EL",
    "display" : "Electronic"
  },
  {
    "code" : "EM",
    "display" : "E-mail"
  },
  {
    "code" : "FX",
    "display" : "Fax"
  },
  {
    "code" : "IP",
    "display" : "In Person"
  },
  {
    "code" : "MA",
    "display" : "Mail"
  },
  {
    "code" : "PA",
    "display" : "Paper"
  },
  {
    "code" : "PH",
    "display" : "Phone"
  },
  {
    "code" : "RE",
    "display" : "Reflexive (Automated system)"
  },
  {
    "code" : "VC",
    "display" : "Video-conference"
  },
  {
    "code" : "VO",
    "display" : "Voice"
  }]
}

```
