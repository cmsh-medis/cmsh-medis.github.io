# 11 要介護度：要介護状態区分コード（035） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **11 要介護度：要介護状態区分コード（035）**

## CodeSystem: 11 要介護度：要介護状態区分コード（035） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-care-grade | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHCareGradeCS |

 
説明自由文：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026-03-24 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d12bde7e-a950-493b-987c-0f8d4bbd1b6b/e3e34c7d/20260324_laws_notice_text_01.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-care-grade",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-care-grade",
  "name" : "CosmosHCareGradeCS",
  "title" : "11 要介護度：要介護状態区分コード（035）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026-03-24\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d12bde7e-a950-493b-987c-0f8d4bbd1b6b/e3e34c7d/20260324_laws_notice_text_01.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 15,
  "concept" : [{
    "code" : "01",
    "display" : "非該当"
  },
  {
    "code" : "06",
    "display" : "事業対象者"
  },
  {
    "code" : "09",
    "display" : "みなし非該当"
  },
  {
    "code" : "11",
    "display" : "経過的要介護"
  },
  {
    "code" : "12",
    "display" : "要支援１"
  },
  {
    "code" : "13",
    "display" : "要支援２"
  },
  {
    "code" : "19",
    "display" : "みなし要支援"
  },
  {
    "code" : "21",
    "display" : "要介護１"
  },
  {
    "code" : "22",
    "display" : "要介護２"
  },
  {
    "code" : "23",
    "display" : "要介護３"
  },
  {
    "code" : "24",
    "display" : "要介護４"
  },
  {
    "code" : "25",
    "display" : "要介護５"
  },
  {
    "code" : "31",
    "display" : "再調査"
  },
  {
    "code" : "88",
    "display" : "取消"
  },
  {
    "code" : "99",
    "display" : "なし"
  }]
}

```
