# 71 Common UCUM Codes for Duration - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **71 Common UCUM Codes for Duration**

## ValueSet: 71 Common UCUM Codes for Duration (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-lab-units-ucum-5 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHLabUnitsUcumVS5 |

 
https://hl7.org/fhir/R4/valueset-duration-units.html HL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。 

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
  "id" : "vs-lab-units-ucum-5",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-lab-units-ucum-5",
  "name" : "CosmosHLabUnitsUcumVS5",
  "title" : "71 Common UCUM Codes for Duration",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "https://hl7.org/fhir/R4/valueset-duration-units.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-lab-units-ucum",
      "concept" : [{
        "code" : "a"
      },
      {
        "code" : "d"
      },
      {
        "code" : "h"
      },
      {
        "code" : "min"
      },
      {
        "code" : "mo"
      },
      {
        "code" : "ms"
      },
      {
        "code" : "s"
      },
      {
        "code" : "wk"
      }]
    }]
  }
}

```
