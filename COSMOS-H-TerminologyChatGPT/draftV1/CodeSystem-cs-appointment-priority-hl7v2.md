# 44 予約優先度：v2 Visit priority code - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **44 予約優先度：v2 Visit priority code**

## CodeSystem: 44 予約優先度：v2 Visit priority code (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-appointment-priority-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAppointmentPriorityHl7v2CS |

 
説明自由文：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0217 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0217 ( Visit priority code) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0217/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-appointment-priority-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-appointment-priority-hl7v2",
  "name" : "CosmosHAppointmentPriorityHl7v2CS",
  "title" : "44 予約優先度：v2 Visit priority code",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0217\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0217 ( Visit priority code)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0217/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "1",
    "display" : "Emergency"
  },
  {
    "code" : "2",
    "display" : "Urgent"
  },
  {
    "code" : "3",
    "display" : "Elective"
  }]
}

```
