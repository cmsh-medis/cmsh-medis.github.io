# 09 飲酒の種類（抽出案） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **09 飲酒の種類（抽出案）**

## ValueSet: 09 飲酒の種類（抽出案） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-alcohol-type-jfagy-1 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAlcoholTypeJfagyVS1 |

 
https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 本成果物の抽出案。酒類分類から分類親のアルコール飲料、エチルアルコール、みりんを除いた16コード。公式飲酒調査ValueSetではない。 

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
  "id" : "vs-alcohol-type-jfagy-1",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-alcohol-type-jfagy-1",
  "name" : "CosmosHAlcoholTypeJfagyVS1",
  "title" : "09 飲酒の種類（抽出案）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n本成果物の抽出案。酒類分類から分類親のアルコール飲料、エチルアルコール、みりんを除いた16コード。公式飲酒調査ValueSetではない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-alcohol-type-jfagy",
      "concept" : [{
        "code" : "J9FH13110000"
      },
      {
        "code" : "J9FH13120000"
      },
      {
        "code" : "J9FH13121100"
      },
      {
        "code" : "J9FH13130000"
      },
      {
        "code" : "J9FH13140000"
      },
      {
        "code" : "J9FH13150000"
      },
      {
        "code" : "J9FH13160000"
      },
      {
        "code" : "J9FH13170000"
      },
      {
        "code" : "J9FH13180000"
      },
      {
        "code" : "J9FH13190000"
      },
      {
        "code" : "J9FH13210000"
      },
      {
        "code" : "J9FH13240000"
      },
      {
        "code" : "J9FH13250000"
      },
      {
        "code" : "J9FH13260000"
      },
      {
        "code" : "J9FH13980000"
      },
      {
        "code" : "J9FH13990000"
      }]
    }]
  }
}

```
