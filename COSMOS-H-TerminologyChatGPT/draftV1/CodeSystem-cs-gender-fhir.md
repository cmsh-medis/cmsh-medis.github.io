# 01 性別：AdministrativeGender - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **01 性別：AdministrativeGender**

## CodeSystem: 01 性別：AdministrativeGender (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-gender-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHGenderFhirCS |

 
説明自由文：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。 
コード体系URI：http://hl7.org/fhir/administrative-gender 
出典の版・時点：4.0.1 
収載範囲：The gender of a person used for administrative purposes. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-administrative-gender.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-gender-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-gender-fhir",
  "name" : "CosmosHGenderFhirCS",
  "title" : "01 性別：AdministrativeGender",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。\n\nコード体系URI：http://hl7.org/fhir/administrative-gender\n\n出典の版・時点：4.0.1\n\n収載範囲：The gender of a person used for administrative purposes.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-administrative-gender.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。",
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
    "code" : "male",
    "display" : "Male",
    "definition" : "Male."
  },
  {
    "code" : "female",
    "display" : "Female",
    "definition" : "Female."
  },
  {
    "code" : "other",
    "display" : "Other",
    "definition" : "Other."
  },
  {
    "code" : "unknown",
    "display" : "Unknown",
    "definition" : "Unknown."
  }]
}

```
