# 15 精神障害者障害等級：精神障害者保健福祉手帳 障害等級 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **15 精神障害者障害等級：精神障害者保健福祉手帳 障害等級**

## CodeSystem: 15 精神障害者障害等級：精神障害者保健福祉手帳 障害等級 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-mental-disability-grade | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHMentalDisabilityGradeCS |

 
説明自由文：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：公開配布物に記載の版。取得日2026-11-30。 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/web/t_doc?dataId=00ta4614&dataType=1 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-mental-disability-grade",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-mental-disability-grade",
  "name" : "CosmosHMentalDisabilityGradeCS",
  "title" : "15 精神障害者障害等級：精神障害者保健福祉手帳 障害等級",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：公開配布物に記載の版。取得日2026-11-30。\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/web/t_doc?dataId=00ta4614&dataType=1\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 3,
  "concept" : [{
    "code" : "1",
    "display" : "1級"
  },
  {
    "code" : "2",
    "display" : "2級"
  },
  {
    "code" : "3",
    "display" : "3級"
  }]
}

```
