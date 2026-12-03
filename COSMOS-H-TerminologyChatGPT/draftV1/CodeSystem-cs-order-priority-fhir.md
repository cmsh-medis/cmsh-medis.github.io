# 59 オーダ優先度：RequestPriority - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **59 オーダ優先度：RequestPriority**

## CodeSystem: 59 オーダ優先度：RequestPriority (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-priority-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHOrderPriorityFhirCS |

 
説明自由文：RequestPriority 
コード体系URI：http://hl7.org/fhir/request-priority 
出典の版・時点：4.0.1 
収載範囲：Identifies the level of importance to be assigned to actioning the request. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-priority.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-order-priority-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-priority-fhir",
  "name" : "CosmosHOrderPriorityFhirCS",
  "title" : "59 オーダ優先度：RequestPriority",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：RequestPriority\n\nコード体系URI：http://hl7.org/fhir/request-priority\n\n出典の版・時点：4.0.1\n\n収載範囲：Identifies the level of importance to be assigned to actioning the request.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-priority.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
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
    "code" : "routine",
    "display" : "Routine",
    "definition" : "The request has normal priority."
  },
  {
    "code" : "urgent",
    "display" : "Urgent",
    "definition" : "The request should be actioned promptly - higher priority than routine."
  },
  {
    "code" : "asap",
    "display" : "ASAP",
    "definition" : "The request should be actioned as soon as possible - higher priority than urgent."
  },
  {
    "code" : "stat",
    "display" : "STAT",
    "definition" : "The request should be actioned immediately - highest possible priority.  E.g. an emergency."
  }]
}

```
