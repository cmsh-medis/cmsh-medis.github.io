# 52 入院経路：Admit source - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **52 入院経路：Admit source**

## CodeSystem: 52 入院経路：Admit source (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admit-source-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAdmitSourceFhirCS |

 
説明自由文：Admit source 
コード体系URI：http://terminology.hl7.org/CodeSystem/admit-source 
出典の版・時点：4.0.1 
収載範囲：This value set defines a set of codes that can be used to indicate from where the patient came in. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-admit-source.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-admit-source-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admit-source-fhir",
  "name" : "CosmosHAdmitSourceFhirCS",
  "title" : "52 入院経路：Admit source",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：Admit source\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/admit-source\n\n出典の版・時点：4.0.1\n\n収載範囲：This value set defines a set of codes that can be used to indicate from where the patient came in.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-admit-source.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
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
    "code" : "hosp-trans",
    "display" : "Transferred from other hospital",
    "definition" : "The Patient has been transferred from another hospital for this encounter."
  },
  {
    "code" : "emd",
    "display" : "From accident/emergency department",
    "definition" : "The patient has been transferred from the emergency department within the hospital. This is typically used in the transition to an inpatient encounter"
  },
  {
    "code" : "outp",
    "display" : "From outpatient department",
    "definition" : "The patient has been transferred from an outpatient department within the hospital."
  },
  {
    "code" : "born",
    "display" : "Born in hospital",
    "definition" : "The patient is a newborn and the encounter will track the baby related activities (as opposed to the Mothers encounter - that may be associated using the newborn encounters partof property)"
  },
  {
    "code" : "gp",
    "display" : "General Practitioner referral",
    "definition" : "The patient has been admitted due to a referred from a General Practitioner."
  },
  {
    "code" : "mp",
    "display" : "Medical Practitioner/physician referral",
    "definition" : "The patient has been admitted due to a referred from a Specialist (as opposed to a General Practitioner)."
  },
  {
    "code" : "nursing",
    "display" : "From nursing home",
    "definition" : "The patient has been transferred from a nursing home."
  },
  {
    "code" : "psych",
    "display" : "From psychiatric hospital",
    "definition" : "The patient has been transferred from a psychiatric facility."
  },
  {
    "code" : "rehab",
    "display" : "From rehabilitation facility",
    "definition" : "The patient has been transferred from a rehabilitation facility or clinic."
  },
  {
    "code" : "other",
    "display" : "Other",
    "definition" : "The patient has been admitted from a source otherwise not specified here."
  }]
}

```
