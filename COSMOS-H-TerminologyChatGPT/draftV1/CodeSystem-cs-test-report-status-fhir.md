# 64 検査報告状態：DiagnosticReportStatus - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **64 検査報告状態：DiagnosticReportStatus**

## CodeSystem: 64 検査報告状態：DiagnosticReportStatus (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-report-status-fhir | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHTestReportStatusFhirCS |

 
説明自由文：DiagnosticReportStatus 
コード体系URI：http://hl7.org/fhir/diagnostic-report-status 
出典の版・時点：4.0.1 
収載範囲：The status of the diagnostic report. content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-diagnostic-report-status.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-test-report-status-fhir",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-report-status-fhir",
  "name" : "CosmosHTestReportStatusFhirCS",
  "title" : "64 検査報告状態：DiagnosticReportStatus",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DiagnosticReportStatus\n\nコード体系URI：http://hl7.org/fhir/diagnostic-report-status\n\n出典の版・時点：4.0.1\n\n収載範囲：The status of the diagnostic report.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-diagnostic-report-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "hierarchyMeaning" : "grouped-by",
  "content" : "complete",
  "count" : 10,
  "property" : [{
    "code" : "source-7",
    "description" : "子概念あり",
    "type" : "string"
  }],
  "concept" : [{
    "code" : "registered",
    "display" : "Registered",
    "definition" : "The existence of the report is registered, but there is nothing yet available."
  },
  {
    "code" : "partial",
    "display" : "Partial",
    "definition" : "This is a partial (e.g. initial, interim or preliminary) report: data in the report may be incomplete or unverified.",
    "property" : [{
      "code" : "source-7",
      "valueString" : "true"
    }],
    "concept" : [{
      "code" : "preliminary",
      "display" : "Preliminary",
      "definition" : "Verified early results are available, but not all  results are final."
    }]
  },
  {
    "code" : "final",
    "display" : "Final",
    "definition" : "The report is complete and verified by an authorized person."
  },
  {
    "code" : "amended",
    "display" : "Amended",
    "definition" : "Subsequent to being final, the report has been modified.  This includes any change in the results, diagnosis, narrative text, or other content of a report that has been issued.",
    "property" : [{
      "code" : "source-7",
      "valueString" : "true"
    }],
    "concept" : [{
      "code" : "corrected",
      "display" : "Corrected",
      "definition" : "Subsequent to being final, the report has been modified  to correct an error in the report or referenced results."
    },
    {
      "code" : "appended",
      "display" : "Appended",
      "definition" : "Subsequent to being final, the report has been modified by adding new content. The existing content is unchanged."
    }]
  },
  {
    "code" : "cancelled",
    "display" : "Cancelled",
    "definition" : "The report is unavailable because the measurement was not started or not completed (also sometimes called \"aborted\")."
  },
  {
    "code" : "entered-in-error",
    "display" : "Entered in Error",
    "definition" : "The report has been withdrawn following a previous final release.  This electronic record should never have existed, though it is possible that real-world decisions were based on it. (If real-world activity has occurred, the status should be \"cancelled\" rather than \"entered-in-error\".)."
  },
  {
    "code" : "unknown",
    "display" : "Unknown",
    "definition" : "The authoring/source system does not know which of the status values currently applies for this observation. Note: This concept is not to be used for \"other\" - one of the listed statuses is presumed to apply, but the authoring/source system does not know which."
  }]
}

```
