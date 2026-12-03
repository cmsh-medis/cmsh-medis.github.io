# 12 意識レベル：Japan Coma Scale（JCS） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **12 意識レベル：Japan Coma Scale（JCS）**

## CodeSystem: 12 意識レベル：Japan Coma Scale（JCS） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-consciousness-jcs | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHConsciousnessJcsCS |

 
説明自由文：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026年度・2026-03-25版 
収載範囲：JCS数値本体10値。付記R/I/Aの組合せ文字列は未列挙。 
引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-consciousness-jcs",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-consciousness-jcs",
  "name" : "CosmosHConsciousnessJcsCS",
  "title" : "12 意識レベル：Japan Coma Scale（JCS）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：JCS数値本体10値。付記R/I/Aの組合せ文字列は未列挙。\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 10,
  "concept" : [{
    "code" : "0",
    "display" : "意識障害なし"
  },
  {
    "code" : "1",
    "display" : "清明とはいえない"
  },
  {
    "code" : "2",
    "display" : "見当識障害あり"
  },
  {
    "code" : "3",
    "display" : "名前、生年月日が言えない"
  },
  {
    "code" : "10",
    "display" : "呼びかけで容易に開眼する"
  },
  {
    "code" : "20",
    "display" : "痛み刺激で開眼する"
  },
  {
    "code" : "30",
    "display" : "かろうじて開眼する"
  },
  {
    "code" : "100",
    "display" : "払いのける動作をする"
  },
  {
    "code" : "200",
    "display" : "手足を少し動かしたり顔をしかめたりする（除脳硬直を含む）"
  },
  {
    "code" : "300",
    "display" : "まったく動かない"
  }]
}

```
