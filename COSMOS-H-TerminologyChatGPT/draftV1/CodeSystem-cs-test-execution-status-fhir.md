# 63 検査実施状態：EventStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **63 検査実施状態：EventStatus**

## CodeSystem: 63 検査実施状態：EventStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-execution-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHTestExecutionStatusFhirCS |

 
説明自由文：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。 
コード体系URI：http://hl7.org/fhir/event-status 
出典の版・時点：4.0.1 
収載範囲：Codes identifying the lifecycle stage of an event. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-event-status.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-test-execution-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-execution-status-fhir",
  "name" : "CosmosHTestExecutionStatusFhirCS",
  "title" : "63 検査実施状態：EventStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。\n\nコード体系URI：http://hl7.org/fhir/event-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Codes identifying the lifecycle stage of an event.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-event-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。",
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
    "code" : "preparation",
    "display" : "Preparation",
    "definition" : "The core event has not started yet, but some staging activities have begun (e.g. surgical suite preparation).  Preparation stages may be tracked for billing purposes."
  },
  {
    "code" : "in-progress",
    "display" : "In Progress",
    "definition" : "The event is currently occurring."
  },
  {
    "code" : "not-done",
    "display" : "Not Done",
    "definition" : "The event was terminated prior to any activity beyond preparation.  I.e. The 'main' activity has not yet begun.  The boundary between preparatory and the 'main' activity is context-specific."
  },
  {
    "code" : "on-hold",
    "display" : "On Hold",
    "definition" : "The event has been temporarily stopped but is expected to resume in the future."
  },
  {
    "code" : "stopped",
    "display" : "Stopped",
    "definition" : "The event was terminated prior to the full completion of the intended activity but after at least some of the 'main' activity (beyond preparation) has occurred."
  },
  {
    "code" : "completed",
    "display" : "Completed",
    "definition" : "The event has now concluded."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in Error",
    "definition" : "This electronic record should never have existed, though it is possible that real-world decisions were based on it.  (If real-world activity has occurred, the status should be \"stopped\" rather than \"entered-in-error\".)."
  },
  {
    "code" : "unknown",
    "display" : "Unknown",
    "definition" : "The authoring/source system does not know which of the status values currently applies for this event.  Note: This concept is not to be used for \"other\" - one of the listed statuses is presumed to apply,  but the authoring/source system does not know which."
  }]
}

```
