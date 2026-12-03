# 06 本人との続柄：v2 Relationship - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **06 本人との続柄：v2 Relationship**

## CodeSystem: 06 本人との続柄：v2 Relationship (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-relationship-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHRelationshipHl7v2CS |

 
説明自由文：v2 Relationship 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0063 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0063 ( Relationship) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0063/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-relationship-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-relationship-hl7v2",
  "name" : "CosmosHRelationshipHl7v2CS",
  "title" : "06 本人との続柄：v2 Relationship",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 Relationship\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0063\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0063 ( Relationship)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0063/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 32,
  "concept" : [{
    "code" : "ASC",
    "display" : "Associate"
  },
  {
    "code" : "BRO",
    "display" : "Brother"
  },
  {
    "code" : "CGV",
    "display" : "Care giver"
  },
  {
    "code" : "CHD",
    "display" : "Child"
  },
  {
    "code" : "DEP",
    "display" : "Handicapped dependent"
  },
  {
    "code" : "DOM",
    "display" : "Life partner"
  },
  {
    "code" : "EMC",
    "display" : "Emergency contact"
  },
  {
    "code" : "EME",
    "display" : "Employee"
  },
  {
    "code" : "EMR",
    "display" : "Employer"
  },
  {
    "code" : "EXF",
    "display" : "Extended family"
  },
  {
    "code" : "FCH",
    "display" : "Foster child"
  },
  {
    "code" : "FND",
    "display" : "Friend"
  },
  {
    "code" : "FTH",
    "display" : "Father"
  },
  {
    "code" : "GCH",
    "display" : "Grandchild"
  },
  {
    "code" : "GRD",
    "display" : "Guardian"
  },
  {
    "code" : "GRP",
    "display" : "Grandparent"
  },
  {
    "code" : "MGR",
    "display" : "Manager"
  },
  {
    "code" : "MTH",
    "display" : "Mother"
  },
  {
    "code" : "NCH",
    "display" : "Natural child"
  },
  {
    "code" : "NON",
    "display" : "None"
  },
  {
    "code" : "OAD",
    "display" : "Other adult"
  },
  {
    "code" : "OTH",
    "display" : "Other"
  },
  {
    "code" : "OWN",
    "display" : "Owner"
  },
  {
    "code" : "PAR",
    "display" : "Parent"
  },
  {
    "code" : "SCH",
    "display" : "Stepchild"
  },
  {
    "code" : "SEL",
    "display" : "Self"
  },
  {
    "code" : "SIB",
    "display" : "Sibling"
  },
  {
    "code" : "SIS",
    "display" : "Sister"
  },
  {
    "code" : "SPO",
    "display" : "Spouse"
  },
  {
    "code" : "TRA",
    "display" : "Trainer"
  },
  {
    "code" : "UNK",
    "display" : "Unknown"
  },
  {
    "code" : "WRD",
    "display" : "Ward of court"
  }]
}

```
