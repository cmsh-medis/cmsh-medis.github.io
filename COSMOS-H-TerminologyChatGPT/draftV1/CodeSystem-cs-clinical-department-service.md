# 37 診療部門：v2 Hospital service - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **37 診療部門：v2 Hospital service**

## CodeSystem: 37 診療部門：v2 Hospital service (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-clinical-department-service | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHClinicalDepartmentServiceCS |

 
説明自由文：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0069 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0069 ( Hospital service) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0069/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-clinical-department-service",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-clinical-department-service",
  "name" : "CosmosHClinicalDepartmentServiceCS",
  "title" : "37 診療部門：v2 Hospital service",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0069\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0069 ( Hospital service)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0069/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 5,
  "concept" : [{
    "code" : "CAR",
    "display" : "Cardiac Service"
  },
  {
    "code" : "MED",
    "display" : "Medical Service"
  },
  {
    "code" : "PUL",
    "display" : "Pulmonary Service"
  },
  {
    "code" : "SUR",
    "display" : "Surgical Service"
  },
  {
    "code" : "URO",
    "display" : "Urology Service"
  }]
}

```
