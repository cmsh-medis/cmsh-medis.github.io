# 29 ABO血液型：ABO血液型（LOINC LL2419-1） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **29 ABO血液型：ABO血液型（LOINC LL2419-1）**

## CodeSystem: 29 ABO血液型：ABO血液型（LOINC LL2419-1） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-abo-loinc | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAboLoincCS |

 
説明自由文：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。 
コード体系URI：http://loinc.org 
出典の版・時点：LOINC 2.81 
収載範囲：回答リストLL2419-1全4値 
引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL2419-1/ 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-abo-loinc",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-abo-loinc",
  "name" : "CosmosHAboLoincCS",
  "title" : "29 ABO血液型：ABO血液型（LOINC LL2419-1）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。\n\nコード体系URI：http://loinc.org\n\n出典の版・時点：LOINC 2.81\n\n収載範囲：回答リストLL2419-1全4値\n\n引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL2419-1/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 4,
  "concept" : [{
    "code" : "LA19710-5",
    "display" : "Group A"
  },
  {
    "code" : "LA19709-7",
    "display" : "Group B"
  },
  {
    "code" : "LA19708-9",
    "display" : "Group O"
  },
  {
    "code" : "LA28449-9",
    "display" : "Group AB"
  }]
}

```
