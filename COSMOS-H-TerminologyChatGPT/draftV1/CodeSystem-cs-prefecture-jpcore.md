# 05 都道府県：JP Core PrefectureNumber CodeSystem - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **05 都道府県：JP Core PrefectureNumber CodeSystem**

## CodeSystem: 05 都道府県：JP Core PrefectureNumber CodeSystem (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-prefecture-jpcore | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHPrefectureJpcoreCS |

 
説明自由文：JP Core PrefectureNumber CodeSystem 
コード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/PrefectureNo-2digits 
出典の版・時点：1.1.1 
収載範囲：全国地方公共団体コードの都道府県コード（ISO 3166-2:JP） content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-prefecture-jpcore",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-prefecture-jpcore",
  "name" : "CosmosHPrefectureJpcoreCS",
  "title" : "05 都道府県：JP Core PrefectureNumber CodeSystem",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：JP Core PrefectureNumber CodeSystem\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/PrefectureNo-2digits\n\n出典の版・時点：1.1.1\n\n収載範囲：全国地方公共団体コードの都道府県コード（ISO 3166-2:JP）\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 47,
  "concept" : [{
    "code" : "01",
    "display" : "北海道"
  },
  {
    "code" : "02",
    "display" : "青森県"
  },
  {
    "code" : "03",
    "display" : "岩手県"
  },
  {
    "code" : "04",
    "display" : "宮城県"
  },
  {
    "code" : "05",
    "display" : "秋田県"
  },
  {
    "code" : "06",
    "display" : "山形県"
  },
  {
    "code" : "07",
    "display" : "福島県"
  },
  {
    "code" : "08",
    "display" : "茨城県"
  },
  {
    "code" : "09",
    "display" : "栃木県"
  },
  {
    "code" : "10",
    "display" : "群馬県"
  },
  {
    "code" : "11",
    "display" : "埼玉県"
  },
  {
    "code" : "12",
    "display" : "千葉県"
  },
  {
    "code" : "13",
    "display" : "東京都"
  },
  {
    "code" : "14",
    "display" : "神奈川県"
  },
  {
    "code" : "15",
    "display" : "新潟県"
  },
  {
    "code" : "16",
    "display" : "富山県"
  },
  {
    "code" : "17",
    "display" : "石川県"
  },
  {
    "code" : "18",
    "display" : "福井県"
  },
  {
    "code" : "19",
    "display" : "山梨県"
  },
  {
    "code" : "20",
    "display" : "長野県"
  },
  {
    "code" : "21",
    "display" : "岐阜県"
  },
  {
    "code" : "22",
    "display" : "静岡県"
  },
  {
    "code" : "23",
    "display" : "愛知県"
  },
  {
    "code" : "24",
    "display" : "三重県"
  },
  {
    "code" : "25",
    "display" : "滋賀県"
  },
  {
    "code" : "26",
    "display" : "京都府"
  },
  {
    "code" : "27",
    "display" : "大阪府"
  },
  {
    "code" : "28",
    "display" : "兵庫県"
  },
  {
    "code" : "29",
    "display" : "奈良県"
  },
  {
    "code" : "30",
    "display" : "和歌山県"
  },
  {
    "code" : "31",
    "display" : "鳥取県"
  },
  {
    "code" : "32",
    "display" : "島根県"
  },
  {
    "code" : "33",
    "display" : "岡山県"
  },
  {
    "code" : "34",
    "display" : "広島県"
  },
  {
    "code" : "35",
    "display" : "山口県"
  },
  {
    "code" : "36",
    "display" : "徳島県"
  },
  {
    "code" : "37",
    "display" : "香川県"
  },
  {
    "code" : "38",
    "display" : "愛媛県"
  },
  {
    "code" : "39",
    "display" : "高知県"
  },
  {
    "code" : "40",
    "display" : "福岡県"
  },
  {
    "code" : "41",
    "display" : "佐賀県"
  },
  {
    "code" : "42",
    "display" : "長崎県"
  },
  {
    "code" : "43",
    "display" : "熊本県"
  },
  {
    "code" : "44",
    "display" : "大分県"
  },
  {
    "code" : "45",
    "display" : "宮崎県"
  },
  {
    "code" : "46",
    "display" : "鹿児島県"
  },
  {
    "code" : "47",
    "display" : "沖縄県"
  }]
}

```
