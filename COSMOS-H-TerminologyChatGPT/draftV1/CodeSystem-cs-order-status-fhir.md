# 60 オーダステータス：RequestStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **60 オーダステータス：RequestStatus**

## CodeSystem: 60 オーダステータス：RequestStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHOrderStatusFhirCS |

 
説明自由文：RequestStatus 
コード体系URI：http://hl7.org/fhir/request-status 
出典の版・時点：4.0.1 
収載範囲：Codes identifying the lifecycle stage of a request. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-status.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-order-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-status-fhir",
  "name" : "CosmosHOrderStatusFhirCS",
  "title" : "60 オーダステータス：RequestStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：RequestStatus\n\nコード体系URI：http://hl7.org/fhir/request-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Codes identifying the lifecycle stage of a request.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "draft",
    "display" : "Draft",
    "definition" : "The request has been created but is not yet complete or ready for action."
  },
  {
    "code" : "active",
    "display" : "Active",
    "definition" : "The request is in force and ready to be acted upon."
  },
  {
    "code" : "on-hold",
    "display" : "On Hold",
    "definition" : "The request (and any implicit authorization to act) has been temporarily withdrawn but is expected to resume in the future."
  },
  {
    "code" : "revoked",
    "display" : "Revoked",
    "definition" : "The request (and any implicit authorization to act) has been terminated prior to the known full completion of the intended actions.  No further activity should occur."
  },
  {
    "code" : "completed",
    "display" : "Completed",
    "definition" : "The activity described by the request has been fully performed.  No further activity will occur."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in Error",
    "definition" : "This request should never have existed and should be considered 'void'.  (It is possible that real-world decisions were based on it.  If real-world activity has occurred, the status should be \"revoked\" rather than \"entered-in-error\".)."
  },
  {
    "code" : "unknown",
    "display" : "Unknown",
    "definition" : "The authoring/source system does not know which of the status values currently applies for this request.  Note: This concept is not to be used for \"other\" - one of the listed statuses is presumed to apply,  but the authoring/source system does not know which."
  }]
}

```
