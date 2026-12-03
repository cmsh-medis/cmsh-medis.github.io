# 53 入院・病床移動・外泊・退院ステータス：EncounterStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **53 入院・病床移動・外泊・退院ステータス：EncounterStatus**

## CodeSystem: 53 入院・病床移動・外泊・退院ステータス：EncounterStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admission-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAdmissionStatusFhirCS |

 
説明自由文：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。 
コード体系URI：http://hl7.org/fhir/encounter-status 
出典の版・時点：4.0.1 
収載範囲：Current state of the encounter. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-status.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-admission-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-admission-status-fhir",
  "name" : "CosmosHAdmissionStatusFhirCS",
  "title" : "53 入院・病床移動・外泊・退院ステータス：EncounterStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。\n\nコード体系URI：http://hl7.org/fhir/encounter-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Current state of the encounter.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 9,
  "concept" : [{
    "code" : "planned",
    "display" : "Planned",
    "definition" : "The Encounter has not yet started."
  },
  {
    "code" : "arrived",
    "display" : "Arrived",
    "definition" : "The Patient is present for the encounter, however is not currently meeting with a practitioner."
  },
  {
    "code" : "triaged",
    "display" : "Triaged",
    "definition" : "The patient has been assessed for the priority of their treatment based on the severity of their condition."
  },
  {
    "code" : "in-progress",
    "display" : "In Progress",
    "definition" : "The Encounter has begun and the patient is present / the practitioner and the patient are meeting."
  },
  {
    "code" : "onleave",
    "display" : "On Leave",
    "definition" : "The Encounter has begun, but the patient is temporarily on leave."
  },
  {
    "code" : "finished",
    "display" : "Finished",
    "definition" : "The Encounter has ended."
  },
  {
    "code" : "cancelled",
    "display" : "Cancelled",
    "definition" : "The Encounter has ended before it has begun."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in Error",
    "definition" : "This instance should not have been part of this patient's medical record."
  },
  {
    "code" : "unknown",
    "display" : "Unknown",
    "definition" : "The encounter status is unknown. Note that \"unknown\" is a value of last resort and every attempt should be made to provide a meaningful value other than \"unknown\"."
  }]
}

```
