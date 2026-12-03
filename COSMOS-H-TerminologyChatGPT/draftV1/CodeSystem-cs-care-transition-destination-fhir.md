# 55 退院後の診療移行先区分：Discharge disposition - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **55 退院後の診療移行先区分：Discharge disposition**

## CodeSystem: 55 退院後の診療移行先区分：Discharge disposition (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-care-transition-destination-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHCareTransitionDestinationFhirCS |

 
説明自由文：退院後の継続診療・療養移行先区分。 
コード体系URI：http://terminology.hl7.org/CodeSystem/discharge-disposition 
出典の版・時点：1.0.1 
収載範囲：This value set defines a set of codes that can be used to where the patient left the hospital. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://terminology.hl7.org/CodeSystem-discharge-disposition.html 配布元: https://terminology.hl7.org/package.tgz 
権利表示・利用条件：This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: https://terminology.hl7.org/license 
備考情報：退院後の継続診療・療養移行先区分。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-care-transition-destination-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-care-transition-destination-fhir",
  "name" : "CosmosHCareTransitionDestinationFhirCS",
  "title" : "55 退院後の診療移行先区分：Discharge disposition",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：退院後の継続診療・療養移行先区分。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/discharge-disposition\n\n出典の版・時点：1.0.1\n\n収載範囲：This value set defines a set of codes that can be used to where the patient left the hospital.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://terminology.hl7.org/CodeSystem-discharge-disposition.html\n配布元: https://terminology.hl7.org/package.tgz\n\n権利表示・利用条件：This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: https://terminology.hl7.org/license\n\n備考情報：退院後の継続診療・療養移行先区分。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 11,
  "concept" : [{
    "code" : "home",
    "display" : "Home",
    "definition" : "The patient was dicharged and has indicated that they are going to return home afterwards."
  },
  {
    "code" : "alt-home",
    "display" : "Alternative home",
    "definition" : "The patient was discharged and has indicated that they are going to return home afterwards, but not the patient's home - e.g. a family member's home."
  },
  {
    "code" : "other-hcf",
    "display" : "Other healthcare facility",
    "definition" : "The patient was transferred to another healthcare facility."
  },
  {
    "code" : "hosp",
    "display" : "Hospice",
    "definition" : "The patient has been discharged into palliative care."
  },
  {
    "code" : "long",
    "display" : "Long-term care",
    "definition" : "The patient has been discharged into long-term care where is likely to be monitored through an ongoing episode-of-care."
  },
  {
    "code" : "aadvice",
    "display" : "Left against advice",
    "definition" : "The patient self discharged against medical advice."
  },
  {
    "code" : "exp",
    "display" : "Expired",
    "definition" : "The patient has deceased during this encounter."
  },
  {
    "code" : "psy",
    "display" : "Psychiatric hospital",
    "definition" : "The patient has been transferred to a psychiatric facility."
  },
  {
    "code" : "rehab",
    "display" : "Rehabilitation",
    "definition" : "The patient was discharged and is to receive post acute care rehabilitation services."
  },
  {
    "code" : "snf",
    "display" : "Skilled nursing facility",
    "definition" : "The patient has been discharged to a skilled nursing facility for the patient to receive additional care."
  },
  {
    "code" : "oth",
    "display" : "Other",
    "definition" : "The discharge disposition has not otherwise defined."
  }]
}

```
