# 56 退院先区分：DPC 退院先 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **56 退院先区分：DPC 退院先**

## CodeSystem: 56 退院先区分：DPC 退院先 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-discharge-destination-dpc | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHDischargeDestinationDpcCS |

 
説明自由文：DPC 退院先 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026年度・2026-03-25版 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-discharge-destination-dpc",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-discharge-destination-dpc",
  "name" : "CosmosHDischargeDestinationDpcCS",
  "title" : "56 退院先区分：DPC 退院先",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DPC 退院先\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 12,
  "concept" : [{
    "code" : "0",
    "display" : "院内の他病棟への転棟"
  },
  {
    "code" : "1",
    "display" : "家庭への退院（当院に通院）"
  },
  {
    "code" : "2",
    "display" : "家庭への退院（他の病院・診療所に通院）"
  },
  {
    "code" : "3",
    "display" : "家庭への退院（その他）"
  },
  {
    "code" : "4",
    "display" : "他の病院・診療所への転院"
  },
  {
    "code" : "5",
    "display" : "介護老人保健施設に入所"
  },
  {
    "code" : "6",
    "display" : "介護老人福祉施設に入所"
  },
  {
    "code" : "7",
    "display" : "社会福祉施設、有料老人ホーム等に入所"
  },
  {
    "code" : "8",
    "display" : "終了（死亡等）"
  },
  {
    "code" : "9",
    "display" : "その他"
  },
  {
    "code" : "a",
    "display" : "介護医療院"
  },
  {
    "code" : "b",
    "display" : "未転棟、未退院"
  }]
}

```
