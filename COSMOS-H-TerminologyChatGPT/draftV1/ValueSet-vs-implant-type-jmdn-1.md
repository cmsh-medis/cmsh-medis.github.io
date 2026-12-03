# 90 インプラント関連名称（抽出案） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **90 インプラント関連名称（抽出案）**

## ValueSet: 90 インプラント関連名称（抽出案） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-implant-type-jmdn-1 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHImplantTypeJmdnVS1 |

 
https://www.std.pmda.go.jp/scripts/stdDB/conf/stdDB_confjmdn.cgi https://www.std.pmda.go.jp/stdDB/Data/InfData/Infetc/JMDN.zip 本成果物で作成した名称による抽出案。名称中の植込・埋込・インプラント・人工関節・人工骨・人工弁を抽出。公式インプラントValueSetではなく、適用漏れ・周辺機器混入の確認が必要。 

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
  "id" : "vs-implant-type-jmdn-1",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ValueSet/vs-implant-type-jmdn-1",
  "name" : "CosmosHImplantTypeJmdnVS1",
  "title" : "90 インプラント関連名称（抽出案）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "https://www.std.pmda.go.jp/scripts/stdDB/conf/stdDB_confjmdn.cgi\nhttps://www.std.pmda.go.jp/stdDB/Data/InfData/Infetc/JMDN.zip\n本成果物で作成した名称による抽出案。名称中の植込・埋込・インプラント・人工関節・人工骨・人工弁を抽出。公式インプラントValueSetではなく、適用漏れ・周辺機器混入の確認が必要。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "compose" : {
    "include" : [{
      "system" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-implant-type-jmdn",
      "concept" : [{
        "code" : "15874004"
      },
      {
        "code" : "32585020"
      },
      {
        "code" : "35687000"
      },
      {
        "code" : "35911104"
      },
      {
        "code" : "35911204"
      },
      {
        "code" : "70384000"
      },
      {
        "code" : "70385000"
      },
      {
        "code" : "70386000"
      },
      {
        "code" : "12913000"
      },
      {
        "code" : "70484009"
      },
      {
        "code" : "35039000"
      },
      {
        "code" : "35223000"
      },
      {
        "code" : "36102000"
      },
      {
        "code" : "36241000"
      },
      {
        "code" : "17756000"
      },
      {
        "code" : "44041000"
      },
      {
        "code" : "44044000"
      },
      {
        "code" : "35945000"
      },
      {
        "code" : "70514000"
      },
      {
        "code" : "70515000"
      },
      {
        "code" : "35852000"
      },
      {
        "code" : "37265000"
      },
      {
        "code" : "34941000"
      },
      {
        "code" : "35266000"
      },
      {
        "code" : "37315000"
      },
      {
        "code" : "37856000"
      },
      {
        "code" : "36175000"
      },
      {
        "code" : "70599000"
      },
      {
        "code" : "70600000"
      },
      {
        "code" : "70615000"
      },
      {
        "code" : "38474000"
      },
      {
        "code" : "34006004"
      },
      {
        "code" : "37278000"
      },
      {
        "code" : "34071000"
      },
      {
        "code" : "35911003"
      },
      {
        "code" : "70426000"
      },
      {
        "code" : "70442000"
      },
      {
        "code" : "16038000"
      },
      {
        "code" : "33704000"
      },
      {
        "code" : "17751000"
      },
      {
        "code" : "16082000"
      },
      {
        "code" : "38158000"
      },
      {
        "code" : "44040000"
      },
      {
        "code" : "44045000"
      },
      {
        "code" : "18074000"
      },
      {
        "code" : "31934000"
      },
      {
        "code" : "31994000"
      },
      {
        "code" : "40808000"
      },
      {
        "code" : "70512000"
      },
      {
        "code" : "36078000"
      },
      {
        "code" : "70586000"
      },
      {
        "code" : "34006009"
      },
      {
        "code" : "34006003"
      },
      {
        "code" : "42347000"
      },
      {
        "code" : "42348000"
      },
      {
        "code" : "42349000"
      },
      {
        "code" : "42350000"
      },
      {
        "code" : "42352000"
      },
      {
        "code" : "42353000"
      },
      {
        "code" : "42354000"
      },
      {
        "code" : "70909000"
      },
      {
        "code" : "70910000"
      },
      {
        "code" : "71030000"
      },
      {
        "code" : "44900003"
      },
      {
        "code" : "71052003"
      },
      {
        "code" : "60789004"
      },
      {
        "code" : "71062004"
      },
      {
        "code" : "58882003"
      },
      {
        "code" : "45061004"
      },
      {
        "code" : "71146004"
      },
      {
        "code" : "43978000"
      },
      {
        "code" : "70401000"
      },
      {
        "code" : "70483009"
      },
      {
        "code" : "43989000"
      },
      {
        "code" : "70819000"
      },
      {
        "code" : "70965002"
      },
      {
        "code" : "71043002"
      },
      {
        "code" : "58988002"
      },
      {
        "code" : "70482000"
      },
      {
        "code" : "70483000"
      },
      {
        "code" : "70722000"
      },
      {
        "code" : "70757000"
      },
      {
        "code" : "36135000"
      },
      {
        "code" : "70965001"
      },
      {
        "code" : "12696000"
      }]
    }]
  }
}

```
