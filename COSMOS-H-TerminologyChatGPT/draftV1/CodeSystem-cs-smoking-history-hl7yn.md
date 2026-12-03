# 07 喫煙歴：v2 Y/N Indicator - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **07 喫煙歴：v2 Y/N Indicator**

## CodeSystem: 07 喫煙歴：v2 Y/N Indicator (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-smoking-history-hl7yn | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHSmokingHistoryHl7ynCS |

 
説明自由文：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-smoking-history-hl7yn",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-smoking-history-hl7yn",
  "name" : "CosmosHSmokingHistoryHl7ynCS",
  "title" : "07 喫煙歴：v2 Y/N Indicator",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "N",
    "display" : "No"
  },
  {
    "code" : "Y",
    "display" : "Yes"
  }]
}

```
