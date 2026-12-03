# 07 喫煙歴：US Core Smoking Status - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **07 喫煙歴：US Core Smoking Status**

## CodeSystem: 07 喫煙歴：US Core Smoking Status (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-smoking-snomed-uscore | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHSmokingSnomedUscoreCS |

 
説明自由文：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。 
コード体系URI：http://snomed.info/sct 
出典の版・時点：US Core 3.1.1 
収載範囲：公開ValueSetの明示列挙コンセプト全件 
引用ベースとなったマスタ出典名またはURL：https://www.hl7.org/fhir/us/core/STU3.1.1/ValueSet-us-core-observation-smokingstatus.html 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-smoking-snomed-uscore",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-smoking-snomed-uscore",
  "name" : "CosmosHSmokingSnomedUscoreCS",
  "title" : "07 喫煙歴：US Core Smoking Status",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。\n\nコード体系URI：http://snomed.info/sct\n\n出典の版・時点：US Core 3.1.1\n\n収載範囲：公開ValueSetの明示列挙コンセプト全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.hl7.org/fhir/us/core/STU3.1.1/ValueSet-us-core-observation-smokingstatus.html\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 8,
  "concept" : [{
    "code" : "449868002",
    "display" : "Current every day smoker"
  },
  {
    "code" : "428041000124106",
    "display" : "Current some day smoker"
  },
  {
    "code" : "8517006",
    "display" : "Former smoker"
  },
  {
    "code" : "266919005",
    "display" : "Never smoker"
  },
  {
    "code" : "77176002",
    "display" : "Smoker, current status unknown"
  },
  {
    "code" : "266927001",
    "display" : "Unknown if ever smoked"
  },
  {
    "code" : "428071000124103",
    "display" : "Current Heavy tobacco smoker"
  },
  {
    "code" : "428061000124105",
    "display" : "Current Light tobacco smoker"
  }]
}

```
