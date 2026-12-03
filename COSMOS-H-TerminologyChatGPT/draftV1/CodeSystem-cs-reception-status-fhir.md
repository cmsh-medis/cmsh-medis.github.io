# 46 診療受付状態：AppointmentStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **46 診療受付状態：AppointmentStatus**

## CodeSystem: 46 診療受付状態：AppointmentStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-reception-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHReceptionStatusFhirCS |

 
説明自由文：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。 
コード体系URI：http://hl7.org/fhir/appointmentstatus 
出典の版・時点：4.0.1 
収載範囲：The free/busy status of an appointment. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-appointmentstatus.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。 

 This Code system is referenced in the content logical definition of the following value sets: 

* [46 受付に関係する状態（抽出案）](ValueSet-vs-reception-status-fhir-1.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-reception-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-reception-status-fhir",
  "name" : "CosmosHReceptionStatusFhirCS",
  "title" : "46 診療受付状態：AppointmentStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。\n\nコード体系URI：http://hl7.org/fhir/appointmentstatus\n\n出典の版・時点：4.0.1\n\n収載範囲：The free/busy status of an appointment.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-appointmentstatus.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。",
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
    "code" : "proposed",
    "display" : "Proposed",
    "definition" : "None of the participant(s) have finalized their acceptance of the appointment request, and the start/end time might not be set yet."
  },
  {
    "code" : "pending",
    "display" : "Pending",
    "definition" : "Some or all of the participant(s) have not finalized their acceptance of the appointment request."
  },
  {
    "code" : "booked",
    "display" : "Booked",
    "definition" : "All participant(s) have been considered and the appointment is confirmed to go ahead at the date/times specified."
  },
  {
    "code" : "arrived",
    "display" : "Arrived",
    "definition" : "The patient/patients has/have arrived and is/are waiting to be seen."
  },
  {
    "code" : "fulfilled",
    "display" : "Fulfilled",
    "definition" : "The planning stages of the appointment are now complete, the encounter resource will exist and will track further status changes. Note that an encounter may exist before the appointment status is fulfilled for many reasons."
  },
  {
    "code" : "cancelled",
    "display" : "Cancelled",
    "definition" : "The appointment has been cancelled."
  },
  {
    "code" : "noshow",
    "display" : "No Show",
    "definition" : "Some or all of the participant(s) have not/did not appear for the appointment (usually the patient)."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in error",
    "definition" : "This instance should not have been part of this patient's medical record."
  },
  {
    "code" : "checked-in",
    "display" : "Checked In",
    "definition" : "When checked in, all pre-encounter administrative work is complete, and the encounter may begin. (where multiple patients are involved, they are all present)."
  },
  {
    "code" : "waitlist",
    "display" : "Waitlisted",
    "definition" : "The appointment has been placed on a waitlist, to be scheduled/confirmed in the future when a slot/service is available.\nA specific time might or might not be pre-allocated."
  }]
}

```
