# 62 検査受付状態：TaskStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **62 検査受付状態：TaskStatus**

## CodeSystem: 62 検査受付状態：TaskStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-lab-reception-task-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHLabReceptionTaskStatusFhirCS |

 
説明自由文：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。 
コード体系URI：http://hl7.org/fhir/task-status 
出典の版・時点：4.0.1 
収載範囲：The current status of the task. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-task-status.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-lab-reception-task-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-lab-reception-task-status-fhir",
  "name" : "CosmosHLabReceptionTaskStatusFhirCS",
  "title" : "62 検査受付状態：TaskStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。\n\nコード体系URI：http://hl7.org/fhir/task-status\n\n出典の版・時点：4.0.1\n\n収載範囲：The current status of the task.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-task-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 12,
  "concept" : [{
    "code" : "draft",
    "display" : "Draft",
    "definition" : "The task is not yet ready to be acted upon."
  },
  {
    "code" : "requested",
    "display" : "Requested",
    "definition" : "The task is ready to be acted upon and action is sought."
  },
  {
    "code" : "received",
    "display" : "Received",
    "definition" : "A potential performer has claimed ownership of the task and is evaluating whether to perform it."
  },
  {
    "code" : "accepted",
    "display" : "Accepted",
    "definition" : "The potential performer has agreed to execute the task but has not yet started work."
  },
  {
    "code" : "rejected",
    "display" : "Rejected",
    "definition" : "The potential performer who claimed ownership of the task has decided not to execute it prior to performing any action."
  },
  {
    "code" : "ready",
    "display" : "Ready",
    "definition" : "The task is ready to be performed, but no action has yet been taken.  Used in place of requested/received/accepted/rejected when request assignment and acceptance is a given."
  },
  {
    "code" : "cancelled",
    "display" : "Cancelled",
    "definition" : "The task was not completed."
  },
  {
    "code" : "in-progress",
    "display" : "In Progress",
    "definition" : "The task has been started but is not yet complete."
  },
  {
    "code" : "on-hold",
    "display" : "On Hold",
    "definition" : "The task has been started but work has been paused."
  },
  {
    "code" : "failed",
    "display" : "Failed",
    "definition" : "The task was attempted but could not be completed due to some error."
  },
  {
    "code" : "completed",
    "display" : "Completed",
    "definition" : "The task has been completed."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in Error",
    "definition" : "The task should never have existed and is retained only because of the possibility it may have used."
  }]
}

```
