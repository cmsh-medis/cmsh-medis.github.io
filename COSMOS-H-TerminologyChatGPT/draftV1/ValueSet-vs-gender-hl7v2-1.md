# 01 J-MIX性別区分表のM/F - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **01 J-MIX性別区分表のM/F**

## ValueSet: 01 J-MIX性別区分表のM/F (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-gender-hl7v2-1 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHGenderHl7v2VS1 |

 
https://www2.medis.or.jp/master/jmix/file/dset_t2.csv J-MIX T0001のM/FとHL7表0001の同コード・同性別を照合した共通部分。コード変換は行っていない。 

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
  "id" : "vs-gender-hl7v2-1",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-gender-hl7v2-1",
  "name" : "CosmosHGenderHl7v2VS1",
  "title" : "01 J-MIX性別区分表のM/F",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\nJ-MIX T0001のM/FとHL7表0001の同コード・同性別を照合した共通部分。コード変換は行っていない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-gender-hl7v2",
      "concept" : [{
        "code" : "F"
      },
      {
        "code" : "M"
      }]
    }]
  }
}

```
