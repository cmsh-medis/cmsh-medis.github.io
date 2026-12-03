# 01 性別：v2 SEX - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **01 性別：v2 SEX**

## CodeSystem: 01 性別：v2 SEX (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-gender-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHGenderHl7v2CS |

 
説明自由文：v2 SEX 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0001 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0001 ( SEX) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0001/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* [01 J-MIX性別区分表のM/F](ValueSet-vs-gender-hl7v2-1.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-gender-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-gender-hl7v2",
  "name" : "CosmosHGenderHl7v2CS",
  "title" : "01 性別：v2 SEX",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 SEX\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0001\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0001 ( SEX)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0001/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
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
    "code" : "A",
    "display" : "Ambiguous"
  },
  {
    "code" : "F",
    "display" : "Female"
  },
  {
    "code" : "M",
    "display" : "Male"
  },
  {
    "code" : "N",
    "display" : "Not applicable"
  },
  {
    "code" : "O",
    "display" : "Other"
  },
  {
    "code" : "U",
    "display" : "Unknown"
  }]
}

```
