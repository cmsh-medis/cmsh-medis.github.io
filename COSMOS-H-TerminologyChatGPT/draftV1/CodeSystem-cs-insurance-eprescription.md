# 40 保険種別：MHLW 厚労省電子処方CDA規格別表11 保険種別コード - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **40 保険種別：MHLW 厚労省電子処方CDA規格別表11 保険種別コード**

## CodeSystem: 40 保険種別：MHLW 厚労省電子処方CDA規格別表11 保険種別コード (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-insurance-eprescription | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHInsuranceEprescriptionCS |

 
説明自由文：MHLW 厚労省電子処方CDA規格別表11 保険種別コード 
コード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/InsuranceMajorCategory 
出典の版・時点：1.1.1 
収載範囲：厚労省電子処方CDA規格別表11 保険種別コード content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-insurance-eprescription",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-insurance-eprescription",
  "name" : "CosmosHInsuranceEprescriptionCS",
  "title" : "40 保険種別：MHLW 厚労省電子処方CDA規格別表11 保険種別コード",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：MHLW 厚労省電子処方CDA規格別表11 保険種別コード\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/InsuranceMajorCategory\n\n出典の版・時点：1.1.1\n\n収載範囲：厚労省電子処方CDA規格別表11 保険種別コード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 8,
  "concept" : [{
    "code" : "1",
    "display" : "医保"
  },
  {
    "code" : "2",
    "display" : "国保"
  },
  {
    "code" : "3",
    "display" : "労災"
  },
  {
    "code" : "4",
    "display" : "自賠責"
  },
  {
    "code" : "5",
    "display" : "公害"
  },
  {
    "code" : "6",
    "display" : "自費"
  },
  {
    "code" : "7",
    "display" : "後期高齢者"
  },
  {
    "code" : "8",
    "display" : "公費"
  }]
}

```
