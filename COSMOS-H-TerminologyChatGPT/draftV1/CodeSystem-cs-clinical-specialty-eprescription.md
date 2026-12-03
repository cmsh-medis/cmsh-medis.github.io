# 39 診療科：MHLW 厚労省電子処方CDA規格別表10 診療科コード - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **39 診療科：MHLW 厚労省電子処方CDA規格別表10 診療科コード**

## CodeSystem: 39 診療科：MHLW 厚労省電子処方CDA規格別表10 診療科コード (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-clinical-specialty-eprescription | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHClinicalSpecialtyEprescriptionCS |

 
説明自由文：MHLW 厚労省電子処方CDA規格別表10 診療科コード 
コード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/MedicationRequestDepartment 
出典の版・時点：1.1.1 
収載範囲：厚労省電子処方CDA規格別表10 診療科コード content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-clinical-specialty-eprescription",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-clinical-specialty-eprescription",
  "name" : "CosmosHClinicalSpecialtyEprescriptionCS",
  "title" : "39 診療科：MHLW 厚労省電子処方CDA規格別表10 診療科コード",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：MHLW 厚労省電子処方CDA規格別表10 診療科コード\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/MedicationRequestDepartment\n\n出典の版・時点：1.1.1\n\n収載範囲：厚労省電子処方CDA規格別表10 診療科コード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 38,
  "concept" : [{
    "code" : "01",
    "display" : "内科"
  },
  {
    "code" : "02",
    "display" : "精神科"
  },
  {
    "code" : "03",
    "display" : "神経科"
  },
  {
    "code" : "04",
    "display" : "神経内科"
  },
  {
    "code" : "05",
    "display" : "呼吸器科"
  },
  {
    "code" : "06",
    "display" : "消化器科"
  },
  {
    "code" : "07",
    "display" : "胃腸科"
  },
  {
    "code" : "08",
    "display" : "循環器科"
  },
  {
    "code" : "09",
    "display" : "小児科"
  },
  {
    "code" : "10",
    "display" : "外科"
  },
  {
    "code" : "11",
    "display" : "整形外科"
  },
  {
    "code" : "12",
    "display" : "形成外科"
  },
  {
    "code" : "13",
    "display" : "美容外科"
  },
  {
    "code" : "14",
    "display" : "脳神経外科"
  },
  {
    "code" : "15",
    "display" : "呼吸器外科"
  },
  {
    "code" : "16",
    "display" : "心臓血管外科"
  },
  {
    "code" : "17",
    "display" : "小児外科"
  },
  {
    "code" : "18",
    "display" : "皮膚泌尿器科"
  },
  {
    "code" : "19",
    "display" : "皮膚科"
  },
  {
    "code" : "20",
    "display" : "泌尿器科"
  },
  {
    "code" : "21",
    "display" : "性病科"
  },
  {
    "code" : "22",
    "display" : "肛門科"
  },
  {
    "code" : "23",
    "display" : "産婦人科"
  },
  {
    "code" : "24",
    "display" : "産科"
  },
  {
    "code" : "25",
    "display" : "婦人科"
  },
  {
    "code" : "26",
    "display" : "眼科"
  },
  {
    "code" : "27",
    "display" : "耳鼻咽喉科"
  },
  {
    "code" : "28",
    "display" : "気管食道科"
  },
  {
    "code" : "30",
    "display" : "放射線科"
  },
  {
    "code" : "31",
    "display" : "麻酔科"
  },
  {
    "code" : "33",
    "display" : "心療内科"
  },
  {
    "code" : "34",
    "display" : "アレルギー科"
  },
  {
    "code" : "35",
    "display" : "リウマチ科"
  },
  {
    "code" : "36",
    "display" : "リハビリテーション科"
  },
  {
    "code" : "37",
    "display" : "病理診断科"
  },
  {
    "code" : "38",
    "display" : "臨床検査科"
  },
  {
    "code" : "39",
    "display" : "救急科"
  },
  {
    "code" : "90",
    "display" : "歯科"
  }]
}

```
