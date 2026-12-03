# 53 入退院・病床移動・外泊のイベント - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **53 入退院・病床移動・外泊のイベント**

## ValueSet: 53 入退院・病床移動・外泊のイベント (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-adt-movement-leave-event-hl7v2-1 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAdtMovementLeaveEventHl7v2VS1 |

 
https://hl7.org/fhir/R4/v2/0003/index.html 本成果物の業務用途別抽出案。 

 **References** 

This value set is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)

### Logical Definition (CLD)

 

### Expansion

-------

 Explanation of the columns that may appear on this page: 

| | |
| :--- | :--- |
| Level | A few code lists that FHIR defines are hierarchical - each code is assigned a level. In this scheme, some codes are under other codes, and imply that the code they are under also applies |
| System | The source of the definition of the code (when the value set draws in codes defined elsewhere) |
| Code | The code (used as the code in the resource instance) |
| Display | The display (used in the*display*element of a[Coding](http://hl7.org/fhir/R4/datatypes.html#Coding)). If there is no display, implementers should not simply display the code, but map the concept into their application |
| Definition | An explanation of the meaning of the concept |
| Comments | Additional notes about how to use the code |



## Resource Content

```json
{
  "resourceType" : "ValueSet",
  "id" : "vs-adt-movement-leave-event-hl7v2-1",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-adt-movement-leave-event-hl7v2-1",
  "name" : "CosmosHAdtMovementLeaveEventHl7v2VS1",
  "title" : "53 入退院・病床移動・外泊のイベント",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "https://hl7.org/fhir/R4/v2/0003/index.html\n本成果物の業務用途別抽出案。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-adt-movement-leave-event-hl7v2",
      "concept" : [{
        "code" : "A01"
      },
      {
        "code" : "A02"
      },
      {
        "code" : "A03"
      },
      {
        "code" : "A11"
      },
      {
        "code" : "A12"
      },
      {
        "code" : "A13"
      },
      {
        "code" : "A21"
      },
      {
        "code" : "A22"
      },
      {
        "code" : "A52"
      },
      {
        "code" : "A53"
      }]
    }]
  }
}

```
