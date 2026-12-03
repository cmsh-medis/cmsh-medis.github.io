# 33 輸血副作用：v2 Transfusion Adverse Reaction - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **33 輸血副作用：v2 Transfusion Adverse Reaction**

## CodeSystem: 33 輸血副作用：v2 Transfusion Adverse Reaction (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-transfusion-adverse-reaction | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHTransfusionAdverseReactionCS |

 
説明自由文：v2 Transfusion Adverse Reaction 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0514 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0514 ( Transfusion Adverse Reaction) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0514/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-transfusion-adverse-reaction",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-transfusion-adverse-reaction",
  "name" : "CosmosHTransfusionAdverseReactionCS",
  "title" : "33 輸血副作用：v2 Transfusion Adverse Reaction",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 Transfusion Adverse Reaction\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0514\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0514 ( Transfusion Adverse Reaction)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0514/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 19,
  "concept" : [{
    "code" : "ABOINC",
    "display" : "ABO Incompatible Transfusion Reaction"
  },
  {
    "code" : "ACUTHEHTR",
    "display" : "Acute Hemolytic Transfusion Reaction"
  },
  {
    "code" : "ALLERGIC1",
    "display" : "Allergic Reaction - First"
  },
  {
    "code" : "ALLERGIC2",
    "display" : "Allergic Reaction - Recurrent"
  },
  {
    "code" : "ALLERGICR",
    "display" : "Allergic Reaction - Repeating"
  },
  {
    "code" : "ANAPHYLAC",
    "display" : "Anaphylactic Reaction"
  },
  {
    "code" : "BACTCONTAM",
    "display" : "Reaction to Bacterial Contamination"
  },
  {
    "code" : "DELAYEDHTR",
    "display" : "Delayed Hemolytic Transfusion Reaction"
  },
  {
    "code" : "DELAYEDSTR",
    "display" : "Delayed Serological Transfusion Reaction"
  },
  {
    "code" : "GVHD",
    "display" : "Graft vs Host Disease - Transfusion - Associated"
  },
  {
    "code" : "HYPOTENS",
    "display" : "Non-hemolytic Hypotensive Reaction"
  },
  {
    "code" : "NONHTR1",
    "display" : "Non-Hemolytic Fever Chill Transfusion Reaction - First"
  },
  {
    "code" : "NONHTR2",
    "display" : "Non-Hemolytic Fever Chill Transfusion Reaction - Recurrent"
  },
  {
    "code" : "NONHTRREC",
    "display" : "Non-Hemolytic Fever Chill Transfusion Reaction - Repeating"
  },
  {
    "code" : "NONIMMUNE",
    "display" : "Non-Immune Hemolysis"
  },
  {
    "code" : "NONSPEC",
    "display" : "Non-Specific, Non-Hemolytic Transfusion Reaction"
  },
  {
    "code" : "NORXN",
    "display" : "No Evidence of Transfusion Reaction"
  },
  {
    "code" : "PTP",
    "display" : "Posttransfusion Purpura"
  },
  {
    "code" : "VOLOVER",
    "display" : "Symptoms most likely due to volume overload"
  }]
}

```
