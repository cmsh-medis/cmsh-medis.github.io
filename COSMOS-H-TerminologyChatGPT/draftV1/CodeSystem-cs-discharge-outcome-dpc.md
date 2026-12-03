# 23 退院時転帰（退院理由）：DPC 退院時転帰 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **23 退院時転帰（退院理由）：DPC 退院時転帰**

## CodeSystem: 23 退院時転帰（退院理由）：DPC 退院時転帰 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-discharge-outcome-dpc | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHDischargeOutcomeDpcCS |

 
説明自由文：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026年度・2026-03-25版 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-discharge-outcome-dpc",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-discharge-outcome-dpc",
  "name" : "CosmosHDischargeOutcomeDpcCS",
  "title" : "23 退院時転帰（退院理由）：DPC 退院時転帰",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 7,
  "concept" : [{
    "code" : "1",
    "display" : "治癒・軽快"
  },
  {
    "code" : "3",
    "display" : "寛解"
  },
  {
    "code" : "4",
    "display" : "不変"
  },
  {
    "code" : "5",
    "display" : "増悪"
  },
  {
    "code" : "6",
    "display" : "最も医療資源を投入した傷病による死亡"
  },
  {
    "code" : "7",
    "display" : "最も医療資源を投入した傷病以外による死亡"
  },
  {
    "code" : "9",
    "display" : "その他（検査入院含む）"
  }]
}

```
