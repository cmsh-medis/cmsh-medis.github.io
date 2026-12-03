# 89 特定器材：特定器材マスター（レセプト電算処理） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **89 特定器材：特定器材マスター（レセプト電算処理）**

## CodeSystem: 89 特定器材：特定器材マスター（レセプト電算処理） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-specified-material-receipt | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHSpecifiedMaterialReceiptCS |

 
説明自由文：取得時点の全件ファイル。金額や有効期間は更新される。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：2026-11-30取得 
収載範囲：ダウンロードした全レコード。 
引用ベースとなったマスタ出典名またはURL：https://shinryohoshu.mhlw.go.jp/shinryohoshu/downloadMenu/tFile 仕様: https://shinryohoshu.mhlw.go.jp/shinryohoshu/file/spec/R08rec1.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：取得時点の全件ファイル。金額や有効期間は更新される。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-specified-material-receipt",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-specified-material-receipt",
  "name" : "CosmosHSpecifiedMaterialReceiptCS",
  "title" : "89 特定器材：特定器材マスター（レセプト電算処理）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：取得時点の全件ファイル。金額や有効期間は更新される。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026-11-30取得\n\n収載範囲：ダウンロードした全レコード。\n\n引用ベースとなったマスタ出典名またはURL：https://shinryohoshu.mhlw.go.jp/shinryohoshu/downloadMenu/tFile\n仕様: https://shinryohoshu.mhlw.go.jp/shinryohoshu/file/spec/R08rec1.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：取得時点の全件ファイル。金額や有効期間は更新される。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 1411,
  "property" : [{
    "code" : "source-7",
    "description" : "単位コード",
    "type" : "string"
  },
  {
    "code" : "source-8",
    "description" : "単位名",
    "type" : "string"
  },
  {
    "code" : "source-9",
    "description" : "金額種別",
    "type" : "string"
  },
  {
    "code" : "source-10",
    "description" : "金額",
    "type" : "string"
  }],
  "concept" : [{
    "code" : "700010000",
    "display" : "半切",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "120.00"
    }]
  },
  {
    "code" : "700020000",
    "display" : "半切（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "120.00"
    }]
  },
  {
    "code" : "700030000",
    "display" : "大角",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115.00"
    }]
  },
  {
    "code" : "700040000",
    "display" : "大角（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115.00"
    }]
  },
  {
    "code" : "700050000",
    "display" : "大四ツ切",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "76.00"
    }]
  },
  {
    "code" : "700060000",
    "display" : "大四ツ切（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "76.00"
    }]
  },
  {
    "code" : "700070000",
    "display" : "大四ツ切（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "76.00"
    }]
  },
  {
    "code" : "700080000",
    "display" : "四ツ切",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62.00"
    }]
  },
  {
    "code" : "700090000",
    "display" : "四ツ切（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62.00"
    }]
  },
  {
    "code" : "700100000",
    "display" : "四ツ切（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62.00"
    }]
  },
  {
    "code" : "700110000",
    "display" : "六ツ切",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "700120000",
    "display" : "六ツ切（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "700130000",
    "display" : "六ツ切（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "700140000",
    "display" : "八ツ切",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46.00"
    }]
  },
  {
    "code" : "700150000",
    "display" : "八ツ切（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46.00"
    }]
  },
  {
    "code" : "700160000",
    "display" : "カビネ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38.00"
    }]
  },
  {
    "code" : "700180000",
    "display" : "標準型（３×４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29.00"
    }]
  },
  {
    "code" : "700190000",
    "display" : "咬合型（５．７×７．６、５．５×７．５又は５．４×７）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27.00"
    }]
  },
  {
    "code" : "700200000",
    "display" : "咬翼型（４．１×３又は２．１×３．５）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40.00"
    }]
  },
  {
    "code" : "700210000",
    "display" : "オルソパントモ型（２０．３×３０．５）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103.00"
    }]
  },
  {
    "code" : "700220000",
    "display" : "オルソパントモ型（１５×３０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "120.00"
    }]
  },
  {
    "code" : "700230000",
    "display" : "小児型（２．２×３．５）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31.00"
    }]
  },
  {
    "code" : "700240000",
    "display" : "間接撮影用フィルム（１０×１０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29.00"
    }]
  },
  {
    "code" : "700250000",
    "display" : "間接撮影用フィルム（７×７）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22.00"
    }]
  },
  {
    "code" : "700260000",
    "display" : "間接撮影用フィルム（６×６）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15.00"
    }]
  },
  {
    "code" : "700270000",
    "display" : "オデルカ用フィルム（１０×１０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "33.00"
    }]
  },
  {
    "code" : "700280000",
    "display" : "オデルカ用フィルム（７×７）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22.00"
    }]
  },
  {
    "code" : "700290000",
    "display" : "マンモグラフィー用フィルム（２４×３０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700300000",
    "display" : "マンモグラフィー用フィルム（２４×３０）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700310000",
    "display" : "マンモグラフィー用フィルム（２０．３×２５．４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700320000",
    "display" : "マンモグラフィー用フィルム（２０．３×２５．４）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700330000",
    "display" : "マンモグラフィー用フィルム（１８×２４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "121.00"
    }]
  },
  {
    "code" : "700340000",
    "display" : "マンモグラフィー用フィルム（１８×２４）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "121.00"
    }]
  },
  {
    "code" : "700350000",
    "display" : "マンモグラフィー用フィルム（１８×２４）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "121.00"
    }]
  },
  {
    "code" : "700590000",
    "display" : "内視鏡検査用フィルム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "700600000",
    "display" : "眼科学的検査用フィルム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "700630000",
    "display" : "フィルム（３０×３５）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "87.00"
    }]
  },
  {
    "code" : "700640000",
    "display" : "フィルム（２４×３０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "68.00"
    }]
  },
  {
    "code" : "700650000",
    "display" : "フィルム（１８×２４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46.00"
    }]
  },
  {
    "code" : "700680000",
    "display" : "小児型（２．４×３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23.00"
    }]
  },
  {
    "code" : "700710000",
    "display" : "画像記録用フィルム（半切）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "226.00"
    }]
  },
  {
    "code" : "700720000",
    "display" : "画像記録用フィルム（半切）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "226.00"
    }]
  },
  {
    "code" : "700730000",
    "display" : "画像記録用フィルム（大角）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "188.00"
    }]
  },
  {
    "code" : "700740000",
    "display" : "画像記録用フィルム（大角）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "188.00"
    }]
  },
  {
    "code" : "700750000",
    "display" : "画像記録用フィルム（大四ツ切）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186.00"
    }]
  },
  {
    "code" : "700760000",
    "display" : "画像記録用フィルム（大四ツ切）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186.00"
    }]
  },
  {
    "code" : "700770000",
    "display" : "画像記録用フィルム（大四ツ切）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186.00"
    }]
  },
  {
    "code" : "700780000",
    "display" : "画像記録用フィルム（Ｂ４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "149.00"
    }]
  },
  {
    "code" : "700790000",
    "display" : "画像記録用フィルム（Ｂ４）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "149.00"
    }]
  },
  {
    "code" : "700800000",
    "display" : "画像記録用フィルム（Ｂ４）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "149.00"
    }]
  },
  {
    "code" : "700810000",
    "display" : "画像記録用フィルム（四ツ切）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700820000",
    "display" : "画像記録用フィルム（四ツ切）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700830000",
    "display" : "画像記録用フィルム（四ツ切）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "135.00"
    }]
  },
  {
    "code" : "700840000",
    "display" : "画像記録用フィルム（六ツ切）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115.00"
    }]
  },
  {
    "code" : "700850000",
    "display" : "画像記録用フィルム（六ツ切）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115.00"
    }]
  },
  {
    "code" : "700860000",
    "display" : "画像記録用フィルム（六ツ切）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115.00"
    }]
  },
  {
    "code" : "700870000",
    "display" : "画像記録用フィルム（２４×３０）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145.00"
    }]
  },
  {
    "code" : "700880000",
    "display" : "画像記録用フィルム（２４×３０）（２分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145.00"
    }]
  },
  {
    "code" : "700890000",
    "display" : "画像記録用フィルム（２４×３０）（４分割）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145.00"
    }]
  },
  {
    "code" : "705040000",
    "display" : "ダイレーター",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2490.00"
    }]
  },
  {
    "code" : "710010001",
    "display" : "血管造影用シースイントロデューサーセット（選択的導入用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18100.00"
    }]
  },
  {
    "code" : "710010004",
    "display" : "中心静脈用カテーテル（標準・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1790.00"
    }]
  },
  {
    "code" : "710010006",
    "display" : "ヘモダイアフィルター",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2600.00"
    }]
  },
  {
    "code" : "710010007",
    "display" : "固定用内副子用ワッシャー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3010.00"
    }]
  },
  {
    "code" : "710010009",
    "display" : "脊椎スクリュー（固定型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63100.00"
    }]
  },
  {
    "code" : "710010010",
    "display" : "脊椎スクリュー（可動型）（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "79100.00"
    }]
  },
  {
    "code" : "710010011",
    "display" : "気管・気管支・大静脈ステント（一時留置型・ストレート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "108000.00"
    }]
  },
  {
    "code" : "710010012",
    "display" : "気管・気管支・大静脈ステント（永久留置型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "146000.00"
    }]
  },
  {
    "code" : "710010014",
    "display" : "ディスポーザブル人工肺（膜型肺・リザーバーあり・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "88100.00"
    }]
  },
  {
    "code" : "710010015",
    "display" : "ディスポーザブル人工肺（膜型肺・リザーバーなし・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "75100.00"
    }]
  },
  {
    "code" : "710010016",
    "display" : "補助人工心臓セット（体外型・成人）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3270000.00"
    }]
  },
  {
    "code" : "710010018",
    "display" : "冠動脈用ステントセット（一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97000.00"
    }]
  },
  {
    "code" : "710010019",
    "display" : "冠動脈用ステントセット（救急処置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "290000.00"
    }]
  },
  {
    "code" : "710010022",
    "display" : "尿路拡張用カテーテル（尿管・尿道用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35000.00"
    }]
  },
  {
    "code" : "710010023",
    "display" : "尿路拡張用カテーテル（腎瘻用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "41000.00"
    }]
  },
  {
    "code" : "710010025",
    "display" : "胸・腹水シャントバルブカテーテル挿入用シースイントロデューサー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2680.00"
    }]
  },
  {
    "code" : "710010026",
    "display" : "冠動脈用ステントセット（再狭窄抑制型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "113000.00"
    }]
  },
  {
    "code" : "710010027",
    "display" : "塞栓用コイル（コイル・水圧式・ワイヤー式デタッチャブル型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "82900.00"
    }]
  },
  {
    "code" : "710010028",
    "display" : "網膜硝子体手術用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29500.00"
    }]
  },
  {
    "code" : "710010035",
    "display" : "体外式連続心拍出量測定用センサー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "37200.00"
    }]
  },
  {
    "code" : "710010043",
    "display" : "カスタムメイド人工骨（Ｓ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "762000.00"
    }]
  },
  {
    "code" : "710010044",
    "display" : "カスタムメイド人工骨（Ｍ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "830000.00"
    }]
  },
  {
    "code" : "710010046",
    "display" : "合成吸収性骨片接合材（中空スクリュー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "66000.00"
    }]
  },
  {
    "code" : "710010048",
    "display" : "人工内耳用ヘッドセット（マイクロホン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38700.00"
    }]
  },
  {
    "code" : "710010049",
    "display" : "人工内耳用ヘッドセット（送信コイル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10300.00"
    }]
  },
  {
    "code" : "710010050",
    "display" : "人工内耳用ヘッドセット（送信ケーブル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2650.00"
    }]
  },
  {
    "code" : "710010051",
    "display" : "人工内耳用ヘッドセット（マグネット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7530.00"
    }]
  },
  {
    "code" : "710010052",
    "display" : "人工内耳用ヘッドセット（接続ケーブル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4480.00"
    }]
  },
  {
    "code" : "710010053",
    "display" : "植込型輸液ポンプ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1420000.00"
    }]
  },
  {
    "code" : "710010055",
    "display" : "経皮的心房中隔欠損閉鎖セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "772000.00"
    }]
  },
  {
    "code" : "710010056",
    "display" : "人工内耳用ヘッドピース",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "59180.00"
    }]
  },
  {
    "code" : "710010057",
    "display" : "人工内耳用ヘッドピースケーブル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4480.00"
    }]
  },
  {
    "code" : "710010058",
    "display" : "ケーブル付き送信コイル（耳掛け型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12950.00"
    }]
  },
  {
    "code" : "710010059",
    "display" : "両室ペーシング機能付き植込型除細動器（単極又は双極用・標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3090000.00"
    }]
  },
  {
    "code" : "710010060",
    "display" : "血管内塞栓促進用補綴材（肝動脈塞栓材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15400.00"
    }]
  },
  {
    "code" : "710010061",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・メイン部分・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1320000.00"
    }]
  },
  {
    "code" : "710010062",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・補助部分）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "299000.00"
    }]
  },
  {
    "code" : "710010063",
    "display" : "中心静脈用カテーテル（酸素飽和度測定機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34300.00"
    }]
  },
  {
    "code" : "710010064",
    "display" : "内視鏡用粘膜下注入材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5040.00"
    }]
  },
  {
    "code" : "710010065",
    "display" : "ペースメーカー（デュアルチャンバ（４型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "507000.00"
    }]
  },
  {
    "code" : "710010066",
    "display" : "合成吸収性骨片接合材（シート・メッシュ型・１５ｃｍ２以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "67200.00"
    }]
  },
  {
    "code" : "710010067",
    "display" : "合成吸収性骨片接合材（シート・メッシュ型・２５ｃｍ２以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "105000.00"
    }]
  },
  {
    "code" : "710010068",
    "display" : "カプセル型内視鏡（小腸用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "76500.00"
    }]
  },
  {
    "code" : "710010069",
    "display" : "在宅中心静脈栄養用輸液セット（本体）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1400.00"
    }]
  },
  {
    "code" : "710010070",
    "display" : "在宅中心静脈栄養用輸液セット（付属品・フーバー針）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "419.00"
    }]
  },
  {
    "code" : "710010071",
    "display" : "在宅中心静脈栄養用輸液セット（付属品・輸液バッグ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "414.00"
    }]
  },
  {
    "code" : "710010072",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・乳幼児用・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94.00"
    }]
  },
  {
    "code" : "710010073",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・乳幼児用・非ＤＥＨＰ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147.00"
    }]
  },
  {
    "code" : "710010074",
    "display" : "栄養カテーテル（経鼻用・乳幼児用・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94.00"
    }]
  },
  {
    "code" : "710010075",
    "display" : "栄養カテーテル（経鼻用・乳幼児用・非ＤＥＨＰ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147.00"
    }]
  },
  {
    "code" : "710010076",
    "display" : "交換用胃瘻カテーテル（胃留置型・バンパー型・ガイドワイヤーあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21700.00"
    }]
  },
  {
    "code" : "710010077",
    "display" : "交換用胃瘻カテーテル（胃留置型・バンパー型・ガイドワイヤーなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15500.00"
    }]
  },
  {
    "code" : "710010079",
    "display" : "脳動静脈奇形手術用等クリップ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6280.00"
    }]
  },
  {
    "code" : "710010080",
    "display" : "人工硬膜（非吸収型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "781.00"
    }]
  },
  {
    "code" : "710010081",
    "display" : "人工硬膜（吸収型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1280.00"
    }]
  },
  {
    "code" : "710010082",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・ペーシング）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "293000.00"
    }]
  },
  {
    "code" : "710010083",
    "display" : "ＰＴＣＡ用カテーテル（スリッピング防止型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "95000.00"
    }]
  },
  {
    "code" : "710010084",
    "display" : "血管内血栓異物除去用留置カテーテル（一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115000.00"
    }]
  },
  {
    "code" : "710010085",
    "display" : "血管内血栓異物除去用留置カテーテル（頸動脈ステント・フィルター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186000.00"
    }]
  },
  {
    "code" : "710010086",
    "display" : "頸動脈用ステントセット（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "160000.00"
    }]
  },
  {
    "code" : "710010087",
    "display" : "ホルモン製剤等注射用ディスポーザブル注射器",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11.00"
    }]
  },
  {
    "code" : "710010088",
    "display" : "在宅中心静脈栄養用輸液セット（本体）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1400.00"
    }]
  },
  {
    "code" : "710010089",
    "display" : "在宅中心静脈栄養用輸液セット（付属品・フーバー針）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "419.00"
    }]
  },
  {
    "code" : "710010090",
    "display" : "在宅中心静脈栄養用輸液セット（付属品・輸液バッグ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "414.00"
    }]
  },
  {
    "code" : "710010091",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・乳幼児用・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94.00"
    }]
  },
  {
    "code" : "710010092",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・乳幼児用・非ＤＥＨＰ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147.00"
    }]
  },
  {
    "code" : "710010093",
    "display" : "万年筆型注入器用注射針（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17.00"
    }]
  },
  {
    "code" : "710010095",
    "display" : "万年筆型注入器用注射針（超微細型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18.00"
    }]
  },
  {
    "code" : "710010096",
    "display" : "携帯型ディスポーザブル注入ポンプ（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3080.00"
    }]
  },
  {
    "code" : "710010099",
    "display" : "中心静脈用カテーテル（標準・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1790.00"
    }]
  },
  {
    "code" : "710010101",
    "display" : "中心静脈用カテーテル（標準・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7210.00"
    }]
  },
  {
    "code" : "710010103",
    "display" : "中心静脈用カテーテル（抗血栓性型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2290.00"
    }]
  },
  {
    "code" : "710010104",
    "display" : "中心静脈用カテーテル（極細型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7490.00"
    }]
  },
  {
    "code" : "710010105",
    "display" : "中心静脈用カテーテル（カフ付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20000.00"
    }]
  },
  {
    "code" : "710010106",
    "display" : "中心静脈用カテーテル（酸素飽和度測定機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34300.00"
    }]
  },
  {
    "code" : "710010107",
    "display" : "人工骨（汎用型・非吸収型・（顆粒・フィラー））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6390.00"
    }]
  },
  {
    "code" : "710010108",
    "display" : "人工骨（汎用型・非吸収型・多孔体）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12400.00"
    }]
  },
  {
    "code" : "710010110",
    "display" : "人工骨（汎用型・非吸収型・形状賦形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14100.00"
    }]
  },
  {
    "code" : "710010111",
    "display" : "人工骨（汎用型・吸収型・（顆粒・フィラー））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12200.00"
    }]
  },
  {
    "code" : "710010112",
    "display" : "人工骨（汎用型・吸収型・多孔体・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14000.00"
    }]
  },
  {
    "code" : "710010113",
    "display" : "カスタムメイド人工関節",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "710010114",
    "display" : "カスタムメイド人工骨（Ｓ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "762000.00"
    }]
  },
  {
    "code" : "710010115",
    "display" : "カスタムメイド人工骨（Ｍ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "830000.00"
    }]
  },
  {
    "code" : "710010117",
    "display" : "合成吸収性骨片接合材（スクリュー（頭蓋・顎・顔面・小骨用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "33000.00"
    }]
  },
  {
    "code" : "710010118",
    "display" : "合成吸収性骨片接合材（ストレートプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38200.00"
    }]
  },
  {
    "code" : "710010119",
    "display" : "合成吸収性骨片接合材（その他のプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54200.00"
    }]
  },
  {
    "code" : "710010120",
    "display" : "合成吸収性骨片接合材（ワッシャー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16500.00"
    }]
  },
  {
    "code" : "710010121",
    "display" : "合成吸収性骨片接合材（ピン（一般用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "39500.00"
    }]
  },
  {
    "code" : "710010122",
    "display" : "固定用内副子（スクリュー）（その他・標準・小型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2930.00"
    }]
  },
  {
    "code" : "710010123",
    "display" : "固定用内副子（プレート）（その他・標準・ストレート型・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20800.00"
    }]
  },
  {
    "code" : "710010124",
    "display" : "固定用内副子（プレート）（その他・標準・メッシュ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "53400.00"
    }]
  },
  {
    "code" : "710010125",
    "display" : "固定用内副子（プレート）（その他・標準・下顎骨等再建）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62300.00"
    }]
  },
  {
    "code" : "710010126",
    "display" : "固定用内副子（プレート）（その他・標準・顎関節用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115000.00"
    }]
  },
  {
    "code" : "710010127",
    "display" : "固定用内副子（プレート）（その他・特殊・骨延長用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "116000.00"
    }]
  },
  {
    "code" : "710010128",
    "display" : "固定用内副子（プレート）（その他・特殊・スクリュー非使用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "176000.00"
    }]
  },
  {
    "code" : "710010129",
    "display" : "固定釘（平面型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15600.00"
    }]
  },
  {
    "code" : "710010130",
    "display" : "固定釘（立体特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30700.00"
    }]
  },
  {
    "code" : "710010131",
    "display" : "固定用金属線（金属線・ワイヤー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16.00"
    }]
  },
  {
    "code" : "710010132",
    "display" : "固定用金属線（金属線・ケーブル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40700.00"
    }]
  },
  {
    "code" : "710010133",
    "display" : "固定用金属ピン（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "505.00"
    }]
  },
  {
    "code" : "710010135",
    "display" : "鼻孔プロテーゼ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3850.00"
    }]
  },
  {
    "code" : "710010136",
    "display" : "皮膚欠損用創傷被覆材（真皮に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6.00"
    }]
  },
  {
    "code" : "710010137",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "710010138",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35.00"
    }]
  },
  {
    "code" : "710010139",
    "display" : "皮膚欠損用創傷被覆材（筋・骨に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25.00"
    }]
  },
  {
    "code" : "710010140",
    "display" : "真皮欠損用グラフト",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "452.00"
    }]
  },
  {
    "code" : "710010141",
    "display" : "非固着性シリコンガーゼ（平坦部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142.00"
    }]
  },
  {
    "code" : "710010142",
    "display" : "非固着性シリコンガーゼ（凹凸部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "309.00"
    }]
  },
  {
    "code" : "710010143",
    "display" : "栄養カテーテル（経鼻用・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "183.00"
    }]
  },
  {
    "code" : "710010144",
    "display" : "栄養カテーテル（経鼻用・乳幼児用・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94.00"
    }]
  },
  {
    "code" : "710010145",
    "display" : "栄養カテーテル（経鼻用・乳幼児用・非ＤＥＨＰ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147.00"
    }]
  },
  {
    "code" : "710010146",
    "display" : "栄養カテーテル（経鼻用・経腸栄養用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1600.00"
    }]
  },
  {
    "code" : "710010147",
    "display" : "栄養カテーテル（経鼻用・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2110.00"
    }]
  },
  {
    "code" : "710010148",
    "display" : "気管内チューブ（カフあり・カフ上部吸引機能あり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2610.00"
    }]
  },
  {
    "code" : "710010149",
    "display" : "気管内チューブ（カフあり・カフ上部吸引機能なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "569.00"
    }]
  },
  {
    "code" : "710010150",
    "display" : "気管内チューブ（カフなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "606.00"
    }]
  },
  {
    "code" : "710010151",
    "display" : "胃管カテーテル（シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "88.00"
    }]
  },
  {
    "code" : "710010152",
    "display" : "胃管カテーテル（ダブルルーメン・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "447.00"
    }]
  },
  {
    "code" : "710010153",
    "display" : "胃管カテーテル（ダブルルーメン・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1510.00"
    }]
  },
  {
    "code" : "710010154",
    "display" : "吸引留置カテーテル（能動吸引型・創部用・軟質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4210.00"
    }]
  },
  {
    "code" : "710010155",
    "display" : "吸引留置カテーテル（能動吸引型・創部用・硬質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4060.00"
    }]
  },
  {
    "code" : "710010156",
    "display" : "吸引留置カテーテル（受動吸引型・チューブドレーン・フィルム型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "264.00"
    }]
  },
  {
    "code" : "710010157",
    "display" : "吸引留置カテーテル（受動吸引型・チューブドレーン・チューブ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "897.00"
    }]
  },
  {
    "code" : "710010158",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233.00"
    }]
  },
  {
    "code" : "710010159",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（２）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "561.00"
    }]
  },
  {
    "code" : "710010160",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（３）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1650.00"
    }]
  },
  {
    "code" : "710010161",
    "display" : "膀胱留置用ディスポーザブルカテーテル（特定（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "741.00"
    }]
  },
  {
    "code" : "710010162",
    "display" : "膀胱留置用ディスポーザブルカテーテル（特定（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2060.00"
    }]
  },
  {
    "code" : "710010163",
    "display" : "膀胱留置用ディスポーザブルカテーテル（圧迫止血）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4610.00"
    }]
  },
  {
    "code" : "710010164",
    "display" : "人工血管（永久留置型・小血管用・標準型・外部サポートあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2560.00"
    }]
  },
  {
    "code" : "710010165",
    "display" : "人工血管（永久留置型・小血管用・標準型・外部サポートなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1870.00"
    }]
  },
  {
    "code" : "710010166",
    "display" : "輸血用血液フィルター（微小凝集塊除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2500.00"
    }]
  },
  {
    "code" : "710010167",
    "display" : "輸血用血液フィルター（赤血球製剤用白血球除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2850.00"
    }]
  },
  {
    "code" : "710010168",
    "display" : "輸血用血液フィルター（血小板製剤用白血球除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3340.00"
    }]
  },
  {
    "code" : "710010169",
    "display" : "歯周組織再生材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9420.00"
    }]
  },
  {
    "code" : "710010172",
    "display" : "歯科鋳造用１４カラット金合金インレー用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15871.00"
    }]
  },
  {
    "code" : "710010173",
    "display" : "歯科鋳造用１４カラット金合金鉤用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16036.00"
    }]
  },
  {
    "code" : "710010174",
    "display" : "歯科用１４カラット金合金鉤用線（金５８．３３％以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16040.00"
    }]
  },
  {
    "code" : "710010175",
    "display" : "歯科用１４カラット合金用金ろう（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15507.00"
    }]
  },
  {
    "code" : "710010176",
    "display" : "歯科鋳造用金銀パラジウム合金（金１２％以上ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5232.00"
    }]
  },
  {
    "code" : "710010180",
    "display" : "歯科用金銀パラジウム合金ろう（金１５％以上ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7770.00"
    }]
  },
  {
    "code" : "710010181",
    "display" : "歯科鋳造用銀合金第１種（銀６０％以上インジウム５％未満）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "296.00"
    }]
  },
  {
    "code" : "710010182",
    "display" : "歯科鋳造用銀合金第２種（銀６０％以上インジウム５％以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "383.00"
    }]
  },
  {
    "code" : "710010183",
    "display" : "歯科用銀ろう（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "335.00"
    }]
  },
  {
    "code" : "710010190",
    "display" : "歯科鋳造用コバルトクロム合金鉤・バー用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27.00"
    }]
  },
  {
    "code" : "710010191",
    "display" : "歯科用コバルトクロム合金線鉤用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "710010192",
    "display" : "歯科用コバルトクロム合金線バー用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "52.00"
    }]
  },
  {
    "code" : "710010193",
    "display" : "歯科用ステンレス鋼線鉤用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2.00"
    }]
  },
  {
    "code" : "710010194",
    "display" : "歯科用ステンレス鋼線バー用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3.00"
    }]
  },
  {
    "code" : "710010197",
    "display" : "陶歯前歯用（真空焼成歯）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "312.00"
    }]
  },
  {
    "code" : "710010198",
    "display" : "陶歯臼歯用（真空焼成歯）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "126.00"
    }]
  },
  {
    "code" : "710010201",
    "display" : "レジン歯前歯用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40.00"
    }]
  },
  {
    "code" : "710010202",
    "display" : "レジン歯臼歯用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29.00"
    }]
  },
  {
    "code" : "710010203",
    "display" : "スルフォン樹脂レジン歯前歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103.00"
    }]
  },
  {
    "code" : "710010204",
    "display" : "スルフォン樹脂レジン歯臼歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "108.00"
    }]
  },
  {
    "code" : "710010205",
    "display" : "硬質レジン歯前歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97.00"
    }]
  },
  {
    "code" : "710010206",
    "display" : "硬質レジン歯臼歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "92.00"
    }]
  },
  {
    "code" : "710010207",
    "display" : "歯冠用加熱重合レジン（粉末ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12.00"
    }]
  },
  {
    "code" : "710010208",
    "display" : "歯冠用加熱重合レジン（液ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4.00"
    }]
  },
  {
    "code" : "710010209",
    "display" : "歯冠用加熱重合硬質レジン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26.00"
    }]
  },
  {
    "code" : "710010210",
    "display" : "歯冠用光重合硬質レジン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "595.00"
    }]
  },
  {
    "code" : "710010211",
    "display" : "義歯床用アクリリック樹脂（粉末ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5.00"
    }]
  },
  {
    "code" : "710010212",
    "display" : "義歯床用アクリリック樹脂（液ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3.00"
    }]
  },
  {
    "code" : "710010213",
    "display" : "義歯床用アクリリック即時硬化樹脂（粉末）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "28.00"
    }]
  },
  {
    "code" : "710010214",
    "display" : "義歯床用アクリリック即時硬化樹脂（液）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18.00"
    }]
  },
  {
    "code" : "710010215",
    "display" : "義歯床用熱可塑性樹脂",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16.00"
    }]
  },
  {
    "code" : "710010216",
    "display" : "歯科用合着・接着材料１（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "461.00"
    }]
  },
  {
    "code" : "710010217",
    "display" : "歯科用合着・接着材料３",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103.00"
    }]
  },
  {
    "code" : "710010218",
    "display" : "歯科用合着・接着材料４",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23.00"
    }]
  },
  {
    "code" : "710010219",
    "display" : "歯科充填用材料１（複合レジン系）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "781.00"
    }]
  },
  {
    "code" : "710010220",
    "display" : "歯科充填用材料２（複合レジン系）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "282.00"
    }]
  },
  {
    "code" : "710010222",
    "display" : "複合レジン築造用（硬化後フィラー６０％以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "280.00"
    }]
  },
  {
    "code" : "710010223",
    "display" : "金属小釘ロック型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "66.00"
    }]
  },
  {
    "code" : "710010224",
    "display" : "金属小釘スクリュー型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "50.00"
    }]
  },
  {
    "code" : "710010225",
    "display" : "金属小釘スクリュー型（金メッキ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "111.00"
    }]
  },
  {
    "code" : "710010226",
    "display" : "乳歯金属冠",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "303.00"
    }]
  },
  {
    "code" : "710010227",
    "display" : "スクリューポスト支台築造用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63.00"
    }]
  },
  {
    "code" : "710010228",
    "display" : "歯科矯正用帯環切歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "161.00"
    }]
  },
  {
    "code" : "710010229",
    "display" : "歯科矯正用帯環犬歯用及び臼歯用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "156.00"
    }]
  },
  {
    "code" : "710010230",
    "display" : "帯環用ブラケット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147.00"
    }]
  },
  {
    "code" : "710010231",
    "display" : "ダイレクトボンド用ブラケット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "299.00"
    }]
  },
  {
    "code" : "710010232",
    "display" : "チューブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "409.00"
    }]
  },
  {
    "code" : "710010233",
    "display" : "ＳＴロック",
    "property" : [{
      "code" : "source-7",
      "valueString" : "8"
    },
    {
      "code" : "source-8",
      "valueString" : "組"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2040.00"
    }]
  },
  {
    "code" : "710010234",
    "display" : "スクリュー床用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "757.00"
    }]
  },
  {
    "code" : "710010235",
    "display" : "スクリュースケレトン用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2330.00"
    }]
  },
  {
    "code" : "710010236",
    "display" : "トラクションバンド",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "323.00"
    }]
  },
  {
    "code" : "710010237",
    "display" : "ネックストラップ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "209.00"
    }]
  },
  {
    "code" : "710010238",
    "display" : "ヘッドギアリトラクター用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3910.00"
    }]
  },
  {
    "code" : "710010239",
    "display" : "ヘッドギアプロトラクター用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10200.00"
    }]
  },
  {
    "code" : "710010240",
    "display" : "チンキャップリトラクター用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "959.00"
    }]
  },
  {
    "code" : "710010241",
    "display" : "チンキャッププロトラクター用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2040.00"
    }]
  },
  {
    "code" : "710010242",
    "display" : "フェイスボウ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "764.00"
    }]
  },
  {
    "code" : "710010243",
    "display" : "矯正用線（丸型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "218.00"
    }]
  },
  {
    "code" : "710010244",
    "display" : "矯正用線（角型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "246.00"
    }]
  },
  {
    "code" : "710010245",
    "display" : "矯正用線（特殊丸型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "387.00"
    }]
  },
  {
    "code" : "710010246",
    "display" : "矯正用線（特殊角型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "452.00"
    }]
  },
  {
    "code" : "710010247",
    "display" : "超弾性矯正用線（丸型及び角型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "533.00"
    }]
  },
  {
    "code" : "710010250",
    "display" : "歯科用コバルトクロム合金線鉤用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "710010251",
    "display" : "歯科用コバルトクロム合金線バー用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "52.00"
    }]
  },
  {
    "code" : "710010252",
    "display" : "歯科鋳造用コバルトクロム合金床用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29.00"
    }]
  },
  {
    "code" : "710010253",
    "display" : "歯科用ステンレス鋼線鉤用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2.00"
    }]
  },
  {
    "code" : "710010254",
    "display" : "歯科用ステンレス鋼線バー用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3.00"
    }]
  },
  {
    "code" : "710010255",
    "display" : "陶歯前歯用（真空焼成歯）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "312.00"
    }]
  },
  {
    "code" : "710010256",
    "display" : "陶歯臼歯用（真空焼成歯）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "126.00"
    }]
  },
  {
    "code" : "710010257",
    "display" : "レジン歯前歯用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40.00"
    }]
  },
  {
    "code" : "710010258",
    "display" : "レジン歯臼歯用（ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29.00"
    }]
  },
  {
    "code" : "710010259",
    "display" : "義歯床用アクリリック樹脂（粉末ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5.00"
    }]
  },
  {
    "code" : "710010260",
    "display" : "義歯床用アクリリック樹脂（液ＪＩＳ適合品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3.00"
    }]
  },
  {
    "code" : "710010261",
    "display" : "歯科用合着・接着材料１（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "461.00"
    }]
  },
  {
    "code" : "710010262",
    "display" : "歯科用合着・接着材料３",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103.00"
    }]
  },
  {
    "code" : "710010263",
    "display" : "歯科用合着・接着材料４",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23.00"
    }]
  },
  {
    "code" : "710010264",
    "display" : "ダイレクトボンド用ボンディング材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "703.00"
    }]
  },
  {
    "code" : "710010265",
    "display" : "シリコン樹脂",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16.00"
    }]
  },
  {
    "code" : "710010266",
    "display" : "超弾性コイルスプリング",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "420.00"
    }]
  },
  {
    "code" : "710010267",
    "display" : "人工膝関節用材（大腿骨側材・全置換用（間）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "322000.00"
    }]
  },
  {
    "code" : "710010268",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・メイン部分・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1430000.00"
    }]
  },
  {
    "code" : "710010269",
    "display" : "血管内光断層撮影用カテーテル（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "132000.00"
    }]
  },
  {
    "code" : "710010270",
    "display" : "心腔内及び大動脈デバイス用（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29900.00"
    }]
  },
  {
    "code" : "710010271",
    "display" : "ＰＴＡバルーンカテーテル（大動脈・血流非遮断型（胸部・腹部用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "66900.00"
    }]
  },
  {
    "code" : "710010272",
    "display" : "ヒト自家移植組織（自家培養表皮・採取・培養キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4460000.00"
    }]
  },
  {
    "code" : "710010273",
    "display" : "デンプン由来吸収性局所止血材（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12600.00"
    }]
  },
  {
    "code" : "710010274",
    "display" : "血管造影用シースイントロデューサーセット（遠位端可動型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "116000.00"
    }]
  },
  {
    "code" : "710010275",
    "display" : "胸郭変形矯正用材料（肋骨間用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1580000.00"
    }]
  },
  {
    "code" : "710010276",
    "display" : "胸郭変形矯正用材料（肋骨腰椎間用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1540000.00"
    }]
  },
  {
    "code" : "710010277",
    "display" : "胸郭変形矯正用材料（肋骨腸骨間用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1470000.00"
    }]
  },
  {
    "code" : "710010278",
    "display" : "胸郭変形矯正用材料（固定クリップ（伸展術時交換用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "71500.00"
    }]
  },
  {
    "code" : "710010279",
    "display" : "経皮的動脈管閉鎖セット（開口部留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "347000.00"
    }]
  },
  {
    "code" : "710010281",
    "display" : "ＰＴＡバルーンカテーテル（スリッピング防止型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "78100.00"
    }]
  },
  {
    "code" : "710010282",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・補助部分・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "344000.00"
    }]
  },
  {
    "code" : "710010284",
    "display" : "ＰＴＡバルーンカテーテル（大動脈・血流遮断型（胸部及び腹部用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "61000.00"
    }]
  },
  {
    "code" : "710010285",
    "display" : "人工股関節用材（骨盤側材・ライナー・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "72300.00"
    }]
  },
  {
    "code" : "710010286",
    "display" : "人工膝関節用材（膝蓋骨材・膝蓋骨置換用（３））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "47500.00"
    }]
  },
  {
    "code" : "710010288",
    "display" : "人工膝関節用材（インサート（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "71500.00"
    }]
  },
  {
    "code" : "710010289",
    "display" : "塞栓用コイル（コイル・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145000.00"
    }]
  },
  {
    "code" : "710010292",
    "display" : "デンプン由来吸収性局所止血材（織布型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "710010294",
    "display" : "歯科用合着・接着材料１（自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "971.00"
    }]
  },
  {
    "code" : "710010295",
    "display" : "歯科用合着・接着材料１（自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "971.00"
    }]
  },
  {
    "code" : "710010300",
    "display" : "携帯型ディスポーザブル注入ポンプ（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3080.00"
    }]
  },
  {
    "code" : "710010301",
    "display" : "皮膚欠損用創傷被覆材（真皮に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6.00"
    }]
  },
  {
    "code" : "710010302",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "710010303",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35.00"
    }]
  },
  {
    "code" : "710010304",
    "display" : "皮膚欠損用創傷被覆材（筋・骨に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25.00"
    }]
  },
  {
    "code" : "710010305",
    "display" : "非固着性シリコンガーゼ（広範囲熱傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1080.00"
    }]
  },
  {
    "code" : "710010306",
    "display" : "非固着性シリコンガーゼ（平坦部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142.00"
    }]
  },
  {
    "code" : "710010307",
    "display" : "非固着性シリコンガーゼ（凹凸部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "309.00"
    }]
  },
  {
    "code" : "710010350",
    "display" : "血管造影用カテーテル（サイジング機能付加型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3230.00"
    }]
  },
  {
    "code" : "710010500",
    "display" : "人工股関節用材（骨盤側材・カップライナー一体型（間）（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "77000.00"
    }]
  },
  {
    "code" : "710010550",
    "display" : "合成吸収性硬膜補強材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65100.00"
    }]
  },
  {
    "code" : "710010551",
    "display" : "消化管用ステントセット（カバーなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "212000.00"
    }]
  },
  {
    "code" : "710010553",
    "display" : "局所陰圧閉鎖処置用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18.00"
    }]
  },
  {
    "code" : "710010601",
    "display" : "脳・脊髄・仙骨神経刺激装置用リード（アダプター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "114000.00"
    }]
  },
  {
    "code" : "710010602",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去用）（１６極以上用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1740000.00"
    }]
  },
  {
    "code" : "710010603",
    "display" : "植込式心臓ペースメーカー用リード（経静脈・誤感知防止型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "126000.00"
    }]
  },
  {
    "code" : "710010604",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・イリゲーション型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "140000.00"
    }]
  },
  {
    "code" : "710010605",
    "display" : "塞栓用コイル（コイル留置用ステント）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "466000.00"
    }]
  },
  {
    "code" : "710010606",
    "display" : "植込型迷走神経電気刺激装置",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1710000.00"
    }]
  },
  {
    "code" : "710010607",
    "display" : "迷走神経刺激装置用リードセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "187000.00"
    }]
  },
  {
    "code" : "710010608",
    "display" : "経皮的心腔内リード除去用レーザーシースセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "311000.00"
    }]
  },
  {
    "code" : "710010609",
    "display" : "白血球吸着用材料（低体重者・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "128000.00"
    }]
  },
  {
    "code" : "710010610",
    "display" : "骨セメント（脊椎用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "535.00"
    }]
  },
  {
    "code" : "710010611",
    "display" : "脳・脊髄・仙骨神経刺激装置用リード（セット・１６極以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "363000.00"
    }]
  },
  {
    "code" : "710010612",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去・１６極・充電）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1900000.00"
    }]
  },
  {
    "code" : "710010613",
    "display" : "ベントカテーテル（成人・ガス注入型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4500.00"
    }]
  },
  {
    "code" : "710010614",
    "display" : "血栓除去用カテーテル（脳血栓除去用・ワイヤー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "286000.00"
    }]
  },
  {
    "code" : "710010615",
    "display" : "狭窄部貫通用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42000.00"
    }]
  },
  {
    "code" : "710010616",
    "display" : "膀胱尿管逆流症治療用注入材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "73400.00"
    }]
  },
  {
    "code" : "710010617",
    "display" : "人工股関節用材（骨盤側材・臼蓋形成用カップ（直）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "184000.00"
    }]
  },
  {
    "code" : "710010618",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステムヘッド（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "90200.00"
    }]
  },
  {
    "code" : "710010619",
    "display" : "オプション部品（人工股関節用部品・骨盤用（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "204000.00"
    }]
  },
  {
    "code" : "710010621",
    "display" : "血管内血栓異物除去用留置カテ（頸動脈ステント・遠位バルーン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "190000.00"
    }]
  },
  {
    "code" : "710010622",
    "display" : "椎体形成用材料セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "339000.00"
    }]
  },
  {
    "code" : "710010623",
    "display" : "脊椎棘間留置材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "200000.00"
    }]
  },
  {
    "code" : "710010625",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステム（直）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "499000.00"
    }]
  },
  {
    "code" : "710010626",
    "display" : "人工膝関節用材（脛骨側材・全置換用（直）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "194000.00"
    }]
  },
  {
    "code" : "710010627",
    "display" : "人工骨（専用型・椎体骨創部閉鎖用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12100.00"
    }]
  },
  {
    "code" : "710010628",
    "display" : "人工骨（専用型・椎体・スクリュー併用用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12600.00"
    }]
  },
  {
    "code" : "710010629",
    "display" : "ペースメーカー（トリプルチャンバ（２型）・単極又は双極）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1350000.00"
    }]
  },
  {
    "code" : "710010630",
    "display" : "生体弁・異種心膜弁（２）（期限付改良加算なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "953000.00"
    }]
  },
  {
    "code" : "710010631",
    "display" : "補助人工心臓セット（植込型・非拍動流型（磁気浮上型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18300000.00"
    }]
  },
  {
    "code" : "710010632",
    "display" : "補助人工心臓セット（植込型・非拍動流型（水循環型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18900000.00"
    }]
  },
  {
    "code" : "710010633",
    "display" : "補助人工心臓セット（水循環回路セット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1100000.00"
    }]
  },
  {
    "code" : "710010634",
    "display" : "外科用接着用材料（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11200.00"
    }]
  },
  {
    "code" : "710010635",
    "display" : "交換用経皮経食道胃管カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17200.00"
    }]
  },
  {
    "code" : "710010639",
    "display" : "オプション部品（人工関節固定強化部品（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15700.00"
    }]
  },
  {
    "code" : "710010640",
    "display" : "血栓除去用カテーテル（脳血栓除去用・破砕吸引型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "448000.00"
    }]
  },
  {
    "code" : "710010641",
    "display" : "心腔内超音波プローブ（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "299000.00"
    }]
  },
  {
    "code" : "710010642",
    "display" : "心腔内超音波プローブ（磁気センサー付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "327000.00"
    }]
  },
  {
    "code" : "710010643",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去・１６極・充・変換）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2160000.00"
    }]
  },
  {
    "code" : "710010645",
    "display" : "体外ペースメーカー用電極（検査機能付加・温度センサー付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "80000.00"
    }]
  },
  {
    "code" : "710010646",
    "display" : "血管造影用圧センサー付材料（血管造影用圧ガイドワイヤー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "128000.00"
    }]
  },
  {
    "code" : "710010649",
    "display" : "携帯型ディスポーザブル注入ポンプ（化学療法用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3100.00"
    }]
  },
  {
    "code" : "710010650",
    "display" : "水循環回路セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1100000.00"
    }]
  },
  {
    "code" : "710010651",
    "display" : "携帯型ディスポーザブル注入ポンプ（化学療法用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3100.00"
    }]
  },
  {
    "code" : "710010654",
    "display" : "腹膜透析液交換セット（交換キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "554.00"
    }]
  },
  {
    "code" : "710010655",
    "display" : "オプション部品（人工関節用部品・カップサポート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "80500.00"
    }]
  },
  {
    "code" : "710010656",
    "display" : "固定用内副子（スクリュー）（その他・特殊・アンカ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29600.00"
    }]
  },
  {
    "code" : "710010657",
    "display" : "固定用金属ピン（一般用・リング型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21100.00"
    }]
  },
  {
    "code" : "710010658",
    "display" : "植込型除細動器（５型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2660000.00"
    }]
  },
  {
    "code" : "710010659",
    "display" : "人工弁輪・僧帽弁用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "264000.00"
    }]
  },
  {
    "code" : "710010660",
    "display" : "人工弁輪・三尖弁用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "210000.00"
    }]
  },
  {
    "code" : "710010661",
    "display" : "ディスポーザブル人工肺（膜型肺・リザーバーあり・低体重・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "122000.00"
    }]
  },
  {
    "code" : "710010662",
    "display" : "ディスポーザブル人工肺（膜型肺・リザーバーなし・低体重・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "121000.00"
    }]
  },
  {
    "code" : "710010663",
    "display" : "ディスポーザブル人工肺（膜型肺・補助循環呼吸型・低体重・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "153000.00"
    }]
  },
  {
    "code" : "710010664",
    "display" : "輸血用血液フィルター（カリウム除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5100.00"
    }]
  },
  {
    "code" : "710010665",
    "display" : "生体組織接着剤調製用キット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "130000.00"
    }]
  },
  {
    "code" : "710010666",
    "display" : "尿道括約筋用補綴材・カフ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "170000.00"
    }]
  },
  {
    "code" : "710010667",
    "display" : "尿道括約筋用補綴材・圧力調整バルーン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "156000.00"
    }]
  },
  {
    "code" : "710010668",
    "display" : "尿道括約筋用補綴材・コントロールポンプ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "427000.00"
    }]
  },
  {
    "code" : "710010669",
    "display" : "インプラント体・標準型（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20200.00"
    }]
  },
  {
    "code" : "710010670",
    "display" : "インプラント体・標準型（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35000.00"
    }]
  },
  {
    "code" : "710010671",
    "display" : "インプラント体・標準型（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23700.00"
    }]
  },
  {
    "code" : "710010672",
    "display" : "インプラント体・特殊型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "58200.00"
    }]
  },
  {
    "code" : "710010673",
    "display" : "暫間装着体（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5860.00"
    }]
  },
  {
    "code" : "710010674",
    "display" : "暫間装着体（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3610.00"
    }]
  },
  {
    "code" : "710010675",
    "display" : "暫間装着体（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3540.00"
    }]
  },
  {
    "code" : "710010676",
    "display" : "暫間装着体（４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1260.00"
    }]
  },
  {
    "code" : "710010677",
    "display" : "スクリュー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2800.00"
    }]
  },
  {
    "code" : "710010678",
    "display" : "アバットメント（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14100.00"
    }]
  },
  {
    "code" : "710010679",
    "display" : "アバットメント（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13700.00"
    }]
  },
  {
    "code" : "710010680",
    "display" : "アバットメント（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26100.00"
    }]
  },
  {
    "code" : "710010681",
    "display" : "アバットメント（４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15800.00"
    }]
  },
  {
    "code" : "710010682",
    "display" : "アタッチメント（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3320.00"
    }]
  },
  {
    "code" : "710010683",
    "display" : "アタッチメント（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13800.00"
    }]
  },
  {
    "code" : "710010684",
    "display" : "アタッチメント（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3400.00"
    }]
  },
  {
    "code" : "710010685",
    "display" : "シリンダー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6990.00"
    }]
  },
  {
    "code" : "710010687",
    "display" : "植込型脳・脊髄電気刺激装置（振戦軽減・１６極以上・充電）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2120000.00"
    }]
  },
  {
    "code" : "710010688",
    "display" : "植込式心臓ペースメーカー用リード（経静脈・４極）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "129000.00"
    }]
  },
  {
    "code" : "710010689",
    "display" : "末梢血管用ステントセット（再狭窄抑制型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233000.00"
    }]
  },
  {
    "code" : "710010690",
    "display" : "両室ペーシング機能付き植込型除細動器（４極用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3260000.00"
    }]
  },
  {
    "code" : "710010691",
    "display" : "中心静脈血酸素飽和度測定用プローブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22700.00"
    }]
  },
  {
    "code" : "710010694",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・ペーシング・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "395000.00"
    }]
  },
  {
    "code" : "710010696",
    "display" : "体外ペースメーカー用電極（検査機能付加・除細動機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "214000.00"
    }]
  },
  {
    "code" : "710010698",
    "display" : "人工肩関節用材（肩甲骨側材・グレノイドコンポーネント・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "144000.00"
    }]
  },
  {
    "code" : "710010699",
    "display" : "人工肩関節用材（上腕骨側材・上腕骨ステム・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "493000.00"
    }]
  },
  {
    "code" : "710010700",
    "display" : "人工骨（汎用型・吸収型・多孔体・蛋白質配合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14600.00"
    }]
  },
  {
    "code" : "710010701",
    "display" : "合成吸収性骨片接合材（頭蓋骨閉鎖用クランプ・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "39500.00"
    }]
  },
  {
    "code" : "710010702",
    "display" : "血管内血栓異物除去用留置カテ（頸動脈ステント・近位バルーン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "160000.00"
    }]
  },
  {
    "code" : "710010703",
    "display" : "皮下グルコース測定用電極",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5530.00"
    }]
  },
  {
    "code" : "710010704",
    "display" : "植込型骨導補聴器（音振動変換器）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "415000.00"
    }]
  },
  {
    "code" : "710010705",
    "display" : "植込型骨導補聴器（接合子付骨導端子）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "127000.00"
    }]
  },
  {
    "code" : "710010706",
    "display" : "植込型骨導補聴器（骨導端子）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "66200.00"
    }]
  },
  {
    "code" : "710010707",
    "display" : "植込型骨導補聴器（接合子）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "70600.00"
    }]
  },
  {
    "code" : "710010708",
    "display" : "脳手術用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38700.00"
    }]
  },
  {
    "code" : "710010709",
    "display" : "人工骨（汎用型・吸収型・多孔体・蛋白質配合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14600.00"
    }]
  },
  {
    "code" : "710010710",
    "display" : "人工股関節用材（骨盤側材・臼蓋形成用カップ（直）・デュアル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "110000.00"
    }]
  },
  {
    "code" : "710010712",
    "display" : "人工股関節用材（骨盤側材料・ライナー・デュアルモビリティ対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "77200.00"
    }]
  },
  {
    "code" : "710010713",
    "display" : "固定用内副子（スクリュー）（一般（生体用合金１）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6970.00"
    }]
  },
  {
    "code" : "710010714",
    "display" : "ペースメーカー（トリプルチャンバ（１型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1260000.00"
    }]
  },
  {
    "code" : "710010715",
    "display" : "補助人工心臓セット（植込型・非拍動流型（軸流型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18900000.00"
    }]
  },
  {
    "code" : "710010716",
    "display" : "下肢動脈狭窄部貫通用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "179000.00"
    }]
  },
  {
    "code" : "710010717",
    "display" : "血管塞栓用プラグ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145000.00"
    }]
  },
  {
    "code" : "710010718",
    "display" : "ヒト自家移植組織（自家培養軟骨・採取・培養キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1000000.00"
    }]
  },
  {
    "code" : "710010719",
    "display" : "子宮用止血バルーンカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18700.00"
    }]
  },
  {
    "code" : "710010720",
    "display" : "心房中隔穿刺針（高周波型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54100.00"
    }]
  },
  {
    "code" : "710010721",
    "display" : "人工股関節用材（骨盤側材・カップライナー一体型（間）（３））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "95500.00"
    }]
  },
  {
    "code" : "710010722",
    "display" : "髄内釘（位置情報表示装置（プローブ・ドリル））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23400.00"
    }]
  },
  {
    "code" : "710010724",
    "display" : "植込型除細動器用カテーテル電極（アダプター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "268000.00"
    }]
  },
  {
    "code" : "710010725",
    "display" : "血管内手術用カテーテル（交換用カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18100.00"
    }]
  },
  {
    "code" : "710010726",
    "display" : "組織拡張器（乳房用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "91800.00"
    }]
  },
  {
    "code" : "710010727",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・メイン部分・分岐）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2060000.00"
    }]
  },
  {
    "code" : "710010729",
    "display" : "神経再生誘導材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "406000.00"
    }]
  },
  {
    "code" : "710010730",
    "display" : "気管支用充填材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20100.00"
    }]
  },
  {
    "code" : "710010731",
    "display" : "陰圧創傷治療用カートリッジ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19800.00"
    }]
  },
  {
    "code" : "710010732",
    "display" : "人工乳房",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103000.00"
    }]
  },
  {
    "code" : "710010733",
    "display" : "人工股関節用材（大腿骨側材・骨頭用・バイポーラカップ（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "150000.00"
    }]
  },
  {
    "code" : "710010734",
    "display" : "人工膝関節用材（大腿骨側材・片側置換用（間）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "185000.00"
    }]
  },
  {
    "code" : "710010736",
    "display" : "髄内釘（横止めスクリュー・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17100.00"
    }]
  },
  {
    "code" : "710010745",
    "display" : "経カテーテル人工生体弁セット（バルーン拡張・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4510000.00"
    }]
  },
  {
    "code" : "710010749",
    "display" : "合成吸収性骨片接合材（頭蓋骨閉鎖用クランプ・汎用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19500.00"
    }]
  },
  {
    "code" : "710010754",
    "display" : "ＰＴＣＡ用カテーテル（再狭窄抑制型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "173000.00"
    }]
  },
  {
    "code" : "710010756",
    "display" : "体温調節用カテーテル（発熱管理型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "77400.00"
    }]
  },
  {
    "code" : "710010757",
    "display" : "人工血管（永久留置型・小血管用・ヘパリン使用・外部サポートあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3700.00"
    }]
  },
  {
    "code" : "710010758",
    "display" : "人工血管（永久留置型・小血管用・ヘパリン使用・外部サポートなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2710.00"
    }]
  },
  {
    "code" : "710010759",
    "display" : "両室ペーシング機能付き植込型除細動器（単極又は双極・自動）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3130000.00"
    }]
  },
  {
    "code" : "710010761",
    "display" : "両室ペーシング機能付き植込型除細動器（４極用・自動）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4090000.00"
    }]
  },
  {
    "code" : "710010763",
    "display" : "カプセル型内視鏡（大腸用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "81300.00"
    }]
  },
  {
    "code" : "710010765",
    "display" : "消化管用ステントセット（カバーあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "268000.00"
    }]
  },
  {
    "code" : "710010769",
    "display" : "人工股関節用材（骨盤側材料・デュアルモビリティ化ライナー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "106000.00"
    }]
  },
  {
    "code" : "710010771",
    "display" : "固定用内副子（プレート）（骨端用（生体用合金１）・矯正（小児））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "86000.00"
    }]
  },
  {
    "code" : "710010773",
    "display" : "人工肩関節用材（上腕骨側材・スペーサー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "100000.00"
    }]
  },
  {
    "code" : "710010774",
    "display" : "人工肩関節用材（上腕骨側材・インサート・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "33100.00"
    }]
  },
  {
    "code" : "710010775",
    "display" : "人工肩関節用材（肩甲骨側材・関節窩ヘッド・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "158000.00"
    }]
  },
  {
    "code" : "710010776",
    "display" : "人工肩関節用材（肩甲骨側材・ベースプレート・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "159000.00"
    }]
  },
  {
    "code" : "710010777",
    "display" : "人工喉頭（音声回復用人工補装具・長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42400.00"
    }]
  },
  {
    "code" : "710010778",
    "display" : "気管・気管支・大静脈ステント（一時留置型・Ｙ字型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "174000.00"
    }]
  },
  {
    "code" : "710010779",
    "display" : "人工心肺回路（個別機能品・血液学的パラメーター測定・センサー付）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20200.00"
    }]
  },
  {
    "code" : "710010781",
    "display" : "人工血管（永久留置型・大血管用・１分岐・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "203000.00"
    }]
  },
  {
    "code" : "710010782",
    "display" : "人工血管（永久留置型・大血管用・２分岐以上・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "257000.00"
    }]
  },
  {
    "code" : "710010784",
    "display" : "人工血管（永久留置型・小血管用・特殊型・外部サポートあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2980.00"
    }]
  },
  {
    "code" : "710010785",
    "display" : "人工血管（永久留置型・小血管用・特殊型・外部サポートなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2230.00"
    }]
  },
  {
    "code" : "710010786",
    "display" : "外科用接着用材料（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "28800.00"
    }]
  },
  {
    "code" : "710010787",
    "display" : "仙骨神経刺激装置（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1010000.00"
    }]
  },
  {
    "code" : "710010789",
    "display" : "歯科用合着・接着材料２（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "259.00"
    }]
  },
  {
    "code" : "710010790",
    "display" : "歯科充填用材料１（グラスアイオノマー系・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "443.00"
    }]
  },
  {
    "code" : "710010791",
    "display" : "歯科充填用材料２（グラスアイオノマー系・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "202.00"
    }]
  },
  {
    "code" : "710010792",
    "display" : "ＣＡＤ／ＣＡＭ冠用材料（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1420.00"
    }]
  },
  {
    "code" : "710010793",
    "display" : "歯科用合着・接着材料２（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "259.00"
    }]
  },
  {
    "code" : "710010794",
    "display" : "歯科矯正用アンカースクリュー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3780.00"
    }]
  },
  {
    "code" : "710010795",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引有・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4020.00"
    }]
  },
  {
    "code" : "710010796",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引有・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5690.00"
    }]
  },
  {
    "code" : "710010797",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引無・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3800.00"
    }]
  },
  {
    "code" : "710010798",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引無・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6080.00"
    }]
  },
  {
    "code" : "710010799",
    "display" : "気管切開後留置用チューブ（在宅）（カフなし気管切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4080.00"
    }]
  },
  {
    "code" : "710010800",
    "display" : "気管切開後留置用チューブ（在宅）（輪状甲状膜切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010801",
    "display" : "気管切開後留置用チューブ（在宅）（保持用気管切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6140.00"
    }]
  },
  {
    "code" : "710010802",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（２管一般（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233.00"
    }]
  },
  {
    "code" : "710010803",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（２）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "561.00"
    }]
  },
  {
    "code" : "710010804",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（３）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1650.00"
    }]
  },
  {
    "code" : "710010805",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（特定（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "741.00"
    }]
  },
  {
    "code" : "710010806",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（特定（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2060.00"
    }]
  },
  {
    "code" : "710010817",
    "display" : "ダイアライザー特定積層型（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5800.00"
    }]
  },
  {
    "code" : "710010818",
    "display" : "吸着型血液浄化器（β２－ミクログロブリン除去用）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21500.00"
    }]
  },
  {
    "code" : "710010819",
    "display" : "皮膚欠損用創傷被覆材（真皮に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6.00"
    }]
  },
  {
    "code" : "710010820",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "710010821",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35.00"
    }]
  },
  {
    "code" : "710010822",
    "display" : "皮膚欠損用創傷被覆材（筋・骨に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25.00"
    }]
  },
  {
    "code" : "710010823",
    "display" : "非固着性シリコンガーゼ（広範囲熱傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1080.00"
    }]
  },
  {
    "code" : "710010824",
    "display" : "非固着性シリコンガーゼ（平坦部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142.00"
    }]
  },
  {
    "code" : "710010825",
    "display" : "非固着性シリコンガーゼ（凹凸部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "309.00"
    }]
  },
  {
    "code" : "710010826",
    "display" : "水循環回路セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1100000.00"
    }]
  },
  {
    "code" : "710010827",
    "display" : "尿管ステントセット（一般型・長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "132000.00"
    }]
  },
  {
    "code" : "710010828",
    "display" : "持続緩徐式血液濾過器（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27400.00"
    }]
  },
  {
    "code" : "710010830",
    "display" : "固定用内副子（プレート）（骨端用（生体用合金１）・患者適合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "81900.00"
    }]
  },
  {
    "code" : "710010831",
    "display" : "脊椎プレート（バスケット型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40700.00"
    }]
  },
  {
    "code" : "710010833",
    "display" : "人工肩関節用材（上腕骨側材・インサート・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54300.00"
    }]
  },
  {
    "code" : "710010834",
    "display" : "人工肩関節用材（肩甲骨側材・ベースプレート・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "187000.00"
    }]
  },
  {
    "code" : "710010835",
    "display" : "人工肩関節用材料（切換用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40300.00"
    }]
  },
  {
    "code" : "710010836",
    "display" : "オプション部品（人工股関節用部品・骨盤用（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "209000.00"
    }]
  },
  {
    "code" : "710010837",
    "display" : "人工内耳用音声信号処理装置（残存聴力活用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "932000.00"
    }]
  },
  {
    "code" : "710010839",
    "display" : "ペースメーカー（トリプルチャンバ（２型）・４極用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1380000.00"
    }]
  },
  {
    "code" : "710010840",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（冷凍・バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "649000.00"
    }]
  },
  {
    "code" : "710010841",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（冷凍・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "138000.00"
    }]
  },
  {
    "code" : "710010843",
    "display" : "血栓除去用カテーテル（脳血栓除去用・自己拡張型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "386000.00"
    }]
  },
  {
    "code" : "710010846",
    "display" : "脳血管用ステントセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "501000.00"
    }]
  },
  {
    "code" : "710010847",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・メイン部分・ＡＵＩ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1110000.00"
    }]
  },
  {
    "code" : "710010848",
    "display" : "オープン型ステントグラフト",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1110000.00"
    }]
  },
  {
    "code" : "710010850",
    "display" : "人工肩関節用材（肩甲骨側材・関節窩ヘッド・部分補正型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "167000.00"
    }]
  },
  {
    "code" : "710010853",
    "display" : "胸郭変形矯正用材料（部品連結用・縦型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "188000.00"
    }]
  },
  {
    "code" : "710010854",
    "display" : "胸郭変形矯正用材料（部品連結用・横型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "348000.00"
    }]
  },
  {
    "code" : "710010855",
    "display" : "ペースメーカー（トリプルチャンバ（３型）・自動調整機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1640000.00"
    }]
  },
  {
    "code" : "710010856",
    "display" : "気管支手術用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "329000.00"
    }]
  },
  {
    "code" : "710010857",
    "display" : "オプション部品（人工膝関節用部品・人工関節用部品（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "219000.00"
    }]
  },
  {
    "code" : "710010864",
    "display" : "大動脈用ステントグラフト（大動脈解離用・ベアステント）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "894000.00"
    }]
  },
  {
    "code" : "710010866",
    "display" : "補助人工心臓セット（体外型・小児・血液ポンプ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6600000.00"
    }]
  },
  {
    "code" : "710010868",
    "display" : "補助人工心臓セット（体外型・小児・心尖部脱血用カニューレ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1070000.00"
    }]
  },
  {
    "code" : "710010870",
    "display" : "補助人工心臓セット（体外型・小児・心房脱血用カニューレ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "721000.00"
    }]
  },
  {
    "code" : "710010872",
    "display" : "補助人工心臓セット（体外型・小児・動脈送血用カニューレ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "798000.00"
    }]
  },
  {
    "code" : "710010874",
    "display" : "補助人工心臓セット（体外型・小児・アクセサリーセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "407000.00"
    }]
  },
  {
    "code" : "710010876",
    "display" : "補助人工心臓セット（体外型・小児・ドライビングチューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "132000.00"
    }]
  },
  {
    "code" : "710010878",
    "display" : "補助人工心臓セット（体外型・小児・コネクティングセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "188000.00"
    }]
  },
  {
    "code" : "710010880",
    "display" : "補助人工心臓セット（体外型・小児・エクステンションセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "198000.00"
    }]
  },
  {
    "code" : "710010882",
    "display" : "ガイディングカテーテル（脳血管用・高度屈曲対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "90300.00"
    }]
  },
  {
    "code" : "710010883",
    "display" : "脳動脈瘤治療用フローダイバーターシステム（動脈内留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1420000.00"
    }]
  },
  {
    "code" : "710010884",
    "display" : "半導体レーザー用プローブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "229000.00"
    }]
  },
  {
    "code" : "710010888",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛・３２極・充電）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1880000.00"
    }]
  },
  {
    "code" : "710010890",
    "display" : "植込型除細動器（３型・皮下植込式電極併用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3120000.00"
    }]
  },
  {
    "code" : "710010891",
    "display" : "植込型除細動器用カテーテル電極（皮下植込式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "602000.00"
    }]
  },
  {
    "code" : "710010892",
    "display" : "人工血管（永久留置型・小血管・セルフシーリング・ヘパリン使用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4200.00"
    }]
  },
  {
    "code" : "710010893",
    "display" : "経カテーテル人工生体弁セット（自己拡張型人工生体弁システム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3740000.00"
    }]
  },
  {
    "code" : "710010896",
    "display" : "ファイバーポスト支台築造用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "583.00"
    }]
  },
  {
    "code" : "710010897",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（２）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "862.00"
    }]
  },
  {
    "code" : "710010898",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（３）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010900",
    "display" : "ダイアライザー（１ａ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1610.00"
    }]
  },
  {
    "code" : "710010902",
    "display" : "ダイアライザー（１ｂ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2090.00"
    }]
  },
  {
    "code" : "710010904",
    "display" : "ダイアライザー（２ａ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1310.00"
    }]
  },
  {
    "code" : "710010906",
    "display" : "ダイアライザー（２ｂ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1820.00"
    }]
  },
  {
    "code" : "710010908",
    "display" : "ダイアライザー（Ｓ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1890.00"
    }]
  },
  {
    "code" : "710010909",
    "display" : "携帯型ディスポーザブル注入ポンプ（ＰＣＡ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4270.00"
    }]
  },
  {
    "code" : "710010910",
    "display" : "血管造影用マイクロカテーテル（遠位端可動型治療用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "74500.00"
    }]
  },
  {
    "code" : "710010912",
    "display" : "携帯型ディスポーザブル注入ポンプ（ＰＣＡ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4270.00"
    }]
  },
  {
    "code" : "710010916",
    "display" : "腎瘻・膀胱瘻用材料（穿刺針）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1910.00"
    }]
  },
  {
    "code" : "710010917",
    "display" : "腎瘻・膀胱瘻用材料（膀胱瘻用穿孔針）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5820.00"
    }]
  },
  {
    "code" : "710010918",
    "display" : "経皮・内視鏡的胆管ドレナージ用材料（カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4600.00"
    }]
  },
  {
    "code" : "710010923",
    "display" : "経皮・内視鏡的胆管ドレナージ用材料（穿刺針）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2020.00"
    }]
  },
  {
    "code" : "710010924",
    "display" : "経皮・内視鏡的胆管ドレナージ用材料（経鼻法用ワイヤー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18800.00"
    }]
  },
  {
    "code" : "710010925",
    "display" : "経皮・内視鏡的胆管ドレナージ用材料（経鼻法用カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7770.00"
    }]
  },
  {
    "code" : "710010926",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（２）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "862.00"
    }]
  },
  {
    "code" : "710010927",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（３）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010929",
    "display" : "ダイアライザー（１ａ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1610.00"
    }]
  },
  {
    "code" : "710010931",
    "display" : "ダイアライザー（１ｂ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2090.00"
    }]
  },
  {
    "code" : "710010933",
    "display" : "ダイアライザー（２ａ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1310.00"
    }]
  },
  {
    "code" : "710010935",
    "display" : "ダイアライザー（２ｂ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1820.00"
    }]
  },
  {
    "code" : "710010937",
    "display" : "ダイアライザー（Ｓ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1890.00"
    }]
  },
  {
    "code" : "710010941",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ネック）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "96400.00"
    }]
  },
  {
    "code" : "710010943",
    "display" : "脊椎スクリュー（アンカー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34500.00"
    }]
  },
  {
    "code" : "710010944",
    "display" : "人工肩関節用材（上腕骨側材・ステムヘッド及トレイ・ステムヘッド）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "214000.00"
    }]
  },
  {
    "code" : "710010945",
    "display" : "人工肩関節用材（上腕骨側材・ステムヘッド及トレイ・トレイ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "50900.00"
    }]
  },
  {
    "code" : "710010946",
    "display" : "人工肘関節用材（関節摺動部材料）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25300.00"
    }]
  },
  {
    "code" : "710010947",
    "display" : "人工肘関節用材（ベアリング・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "9"
    },
    {
      "code" : "source-8",
      "valueString" : "セット"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "162000.00"
    }]
  },
  {
    "code" : "710010948",
    "display" : "人工肘関節用材（ベアリング・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "9"
    },
    {
      "code" : "source-8",
      "valueString" : "セット"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "194000.00"
    }]
  },
  {
    "code" : "710010949",
    "display" : "組織代用人工繊維布（心血管系用・心血管修復パッチ・小児）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1570.00"
    }]
  },
  {
    "code" : "710010950",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "505000.00"
    }]
  },
  {
    "code" : "710010952",
    "display" : "経皮的挿入用カニューレ（成人・先端強化型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40000.00"
    }]
  },
  {
    "code" : "710010953",
    "display" : "送脱血カニューレ（小児・シングル標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4770.00"
    }]
  },
  {
    "code" : "710010954",
    "display" : "送脱血カニューレ（小児・シングル強化）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6590.00"
    }]
  },
  {
    "code" : "710010955",
    "display" : "送脱血カニューレ（小児・２段標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8640.00"
    }]
  },
  {
    "code" : "710010956",
    "display" : "送脱血カニューレ（小児・２段強化）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8340.00"
    }]
  },
  {
    "code" : "710010957",
    "display" : "心筋保護用カニューレ（小児・ルート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4060.00"
    }]
  },
  {
    "code" : "710010958",
    "display" : "心筋保護用カニューレ（小児・コロナリー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6420.00"
    }]
  },
  {
    "code" : "710010959",
    "display" : "心筋保護用カニューレ（小児・レトロ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19900.00"
    }]
  },
  {
    "code" : "710010960",
    "display" : "ベントカテーテル（小児・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3510.00"
    }]
  },
  {
    "code" : "710010961",
    "display" : "ベントカテーテル（小児・ガス注入型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4500.00"
    }]
  },
  {
    "code" : "710010962",
    "display" : "経皮的挿入用カニューレ（小児・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38200.00"
    }]
  },
  {
    "code" : "710010963",
    "display" : "血管内異物除去用カテーテル（リードロッキングデバイス）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "91000.00"
    }]
  },
  {
    "code" : "710010964",
    "display" : "血管内異物除去用カテーテル（リード抜去スネアセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142000.00"
    }]
  },
  {
    "code" : "710010965",
    "display" : "ヒト自家移植組織（自家培養表皮・調製・移植キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "154000.00"
    }]
  },
  {
    "code" : "710010966",
    "display" : "ヒト自家移植組織（自家培養軟骨・調製・移植キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1890000.00"
    }]
  },
  {
    "code" : "710010967",
    "display" : "血管造影用圧センサー付材料（血管造影用圧カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "118000.00"
    }]
  },
  {
    "code" : "710010968",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（２）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "862.00"
    }]
  },
  {
    "code" : "710010969",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（３）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010970",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引有・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4020.00"
    }]
  },
  {
    "code" : "710010971",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引有・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5690.00"
    }]
  },
  {
    "code" : "710010972",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引無・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3800.00"
    }]
  },
  {
    "code" : "710010973",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引無・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6080.00"
    }]
  },
  {
    "code" : "710010974",
    "display" : "気管切開後留置用チューブ（一般・カフなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4080.00"
    }]
  },
  {
    "code" : "710010975",
    "display" : "気管切開後留置用チューブ（輪状甲状膜切開）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010976",
    "display" : "気管切開後留置用チューブ（保持用気管切開）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6140.00"
    }]
  },
  {
    "code" : "710010977",
    "display" : "神経再生誘導材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "406000.00"
    }]
  },
  {
    "code" : "710010978",
    "display" : "携帯型ディスポーザブル注入ポンプ（化学療法用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3100.00"
    }]
  },
  {
    "code" : "710010979",
    "display" : "携帯型ディスポーザブル注入ポンプ（ＰＣＡ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4270.00"
    }]
  },
  {
    "code" : "710010980",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（２）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "862.00"
    }]
  },
  {
    "code" : "710010981",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（３）・閉鎖式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "710010983",
    "display" : "ダイアライザー（１ａ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1610.00"
    }]
  },
  {
    "code" : "710010985",
    "display" : "ダイアライザー（１ｂ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2090.00"
    }]
  },
  {
    "code" : "710010987",
    "display" : "ダイアライザー（２ａ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1310.00"
    }]
  },
  {
    "code" : "710010989",
    "display" : "ダイアライザー（２ｂ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1820.00"
    }]
  },
  {
    "code" : "710010991",
    "display" : "ダイアライザー（Ｓ型）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1890.00"
    }]
  },
  {
    "code" : "710010992",
    "display" : "カスタムメイド人工骨プレート（プレート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "799000.00"
    }]
  },
  {
    "code" : "710010999",
    "display" : "オプション部品（その他の関節固定用材料用部品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "204000.00"
    }]
  },
  {
    "code" : "710011000",
    "display" : "気管・気管支・大静脈ステント（永久留置型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "151000.00"
    }]
  },
  {
    "code" : "710011001",
    "display" : "体温調節用カテーテル（体温管理型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "81100.00"
    }]
  },
  {
    "code" : "710011004",
    "display" : "人工中耳用材料（人工中耳用インプラント）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1120000.00"
    }]
  },
  {
    "code" : "710011005",
    "display" : "人工中耳用材料（人工中耳用音声信号処理装置）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "639000.00"
    }]
  },
  {
    "code" : "710011006",
    "display" : "人工中耳用材料（人工中耳用オプション部品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40300.00"
    }]
  },
  {
    "code" : "710011007",
    "display" : "中心静脈用カテーテル（抗菌型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9730.00"
    }]
  },
  {
    "code" : "710011008",
    "display" : "合成吸収性癒着防止材（スプレー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7260.00"
    }]
  },
  {
    "code" : "710011010",
    "display" : "末梢血管用ステントグラフト（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "322000.00"
    }]
  },
  {
    "code" : "710011011",
    "display" : "末梢血管用ステントグラフト（長病変対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "433000.00"
    }]
  },
  {
    "code" : "710011012",
    "display" : "植込型脳・脊髄電気刺激装置（振戦軽減用）（１６極以上用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1710000.00"
    }]
  },
  {
    "code" : "710011014",
    "display" : "冠動脈用ステントセット（生体吸収・再狭窄抑制型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "249000.00"
    }]
  },
  {
    "code" : "710011015",
    "display" : "下大静脈留置フィルターセット（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "170000.00"
    }]
  },
  {
    "code" : "710011017",
    "display" : "ペースメーカー（シングルチャンバ・リード一体型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1060000.00"
    }]
  },
  {
    "code" : "710011019",
    "display" : "静脈弁カッター（オーバーザワイヤー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "87600.00"
    }]
  },
  {
    "code" : "710011020",
    "display" : "経皮的胆道拡張用バルーンカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63700.00"
    }]
  },
  {
    "code" : "710011021",
    "display" : "補助循環用ポンプカテーテル（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2570000.00"
    }]
  },
  {
    "code" : "710011022",
    "display" : "ＰＴＡバルーンカテーテル（再狭窄抑制型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "173000.00"
    }]
  },
  {
    "code" : "710011023",
    "display" : "人工椎間板",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "301000.00"
    }]
  },
  {
    "code" : "710011024",
    "display" : "体表面用電場電極（膠芽腫用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35900.00"
    }]
  },
  {
    "code" : "710011025",
    "display" : "ＣＡＤ／ＣＡＭ冠用材料（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2730.00"
    }]
  },
  {
    "code" : "710011027",
    "display" : "経皮的挿入用カニューレ（小児・先端強化型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42400.00"
    }]
  },
  {
    "code" : "710011028",
    "display" : "中心静脈用カテーテル（末梢留置型・標準型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1700.00"
    }]
  },
  {
    "code" : "710011029",
    "display" : "中心静脈用カテーテル（末梢留置型・標準型・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7320.00"
    }]
  },
  {
    "code" : "710011030",
    "display" : "中心静脈用カテーテル（末梢留置型・特殊型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13400.00"
    }]
  },
  {
    "code" : "710011031",
    "display" : "中心静脈用カテーテル（末梢留置型・特殊型・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20900.00"
    }]
  },
  {
    "code" : "710011032",
    "display" : "経皮的僧帽弁クリップシステム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2680000.00"
    }]
  },
  {
    "code" : "710011033",
    "display" : "経皮的僧帽弁クリップシステム（加算）（２個以上使用する場合）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1340000.00"
    }]
  },
  {
    "code" : "710011034",
    "display" : "ガイドワイヤー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2580.00"
    }]
  },
  {
    "code" : "710011035",
    "display" : "ドレナージカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6040.00"
    }]
  },
  {
    "code" : "710011036",
    "display" : "中心静脈用カテーテル（抗菌型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9730.00"
    }]
  },
  {
    "code" : "710011037",
    "display" : "中心静脈用カテーテル（末梢留置型・標準型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1700.00"
    }]
  },
  {
    "code" : "710011038",
    "display" : "中心静脈用カテーテル（末梢留置型・標準型・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7320.00"
    }]
  },
  {
    "code" : "710011039",
    "display" : "中心静脈用カテーテル（末梢留置型・特殊型・シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13400.00"
    }]
  },
  {
    "code" : "710011040",
    "display" : "中心静脈用カテーテル（末梢留置型・特殊型・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20900.00"
    }]
  },
  {
    "code" : "710011041",
    "display" : "組織代用人工繊維布（臓器欠損補強用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "165.00"
    }]
  },
  {
    "code" : "710011042",
    "display" : "口腔粘膜保護材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "766.00"
    }]
  },
  {
    "code" : "710011043",
    "display" : "歯科用合着・接着材料２（自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "312.00"
    }]
  },
  {
    "code" : "710011044",
    "display" : "歯科充填用材料１（グラスアイオノマー系・自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "514.00"
    }]
  },
  {
    "code" : "710011045",
    "display" : "歯科充填用材料２（グラスアイオノマー系・自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "419.00"
    }]
  },
  {
    "code" : "710011046",
    "display" : "義歯床用軟質裏装材・シリコーン系",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "208.00"
    }]
  },
  {
    "code" : "710011047",
    "display" : "義歯床用軟質裏装材・アクリル系・粉末",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "710011048",
    "display" : "義歯床用軟質裏装材・アクリル系・液",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31.00"
    }]
  },
  {
    "code" : "710011049",
    "display" : "スクリュー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2800.00"
    }]
  },
  {
    "code" : "710011050",
    "display" : "アバットメント（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14100.00"
    }]
  },
  {
    "code" : "710011051",
    "display" : "アバットメント（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13700.00"
    }]
  },
  {
    "code" : "710011052",
    "display" : "アバットメント（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26100.00"
    }]
  },
  {
    "code" : "710011053",
    "display" : "アバットメント（４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15800.00"
    }]
  },
  {
    "code" : "710011054",
    "display" : "アタッチメント（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3320.00"
    }]
  },
  {
    "code" : "710011055",
    "display" : "アタッチメント（２）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13800.00"
    }]
  },
  {
    "code" : "710011056",
    "display" : "アタッチメント（３）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3400.00"
    }]
  },
  {
    "code" : "710011057",
    "display" : "シリンダー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6990.00"
    }]
  },
  {
    "code" : "710011058",
    "display" : "歯冠用高強度硬質レジン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1970.00"
    }]
  },
  {
    "code" : "710011059",
    "display" : "歯冠用グラスファイバー・棒状",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1150.00"
    }]
  },
  {
    "code" : "710011060",
    "display" : "歯冠用グラスファイバー・シート状",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "365.00"
    }]
  },
  {
    "code" : "710011061",
    "display" : "歯科用合着・接着材料２（自動練和型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "312.00"
    }]
  },
  {
    "code" : "710011062",
    "display" : "甲状軟骨固定用器具",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "194000.00"
    }]
  },
  {
    "code" : "710011064",
    "display" : "放射線治療用合成吸収性材料（ハイドロゲル型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "196000.00"
    }]
  },
  {
    "code" : "710011065",
    "display" : "骨充填用スペーサー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3100.00"
    }]
  },
  {
    "code" : "710011066",
    "display" : "血管内異物除去用カテーテル（大血管用ローテーションシース）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "268000.00"
    }]
  },
  {
    "code" : "710011069",
    "display" : "生体弁（異種心膜弁（２）システム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1050000.00"
    }]
  },
  {
    "code" : "710011070",
    "display" : "永久歯金属冠",
    "property" : [{
      "code" : "source-7",
      "valueString" : "7"
    },
    {
      "code" : "source-8",
      "valueString" : "本"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "294.00"
    }]
  },
  {
    "code" : "710011071",
    "display" : "腹部開放創用局所陰圧閉鎖キット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97600.00"
    }]
  },
  {
    "code" : "710011072",
    "display" : "血栓除去用カテーテル（脳血栓除去用・直接吸引型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "246000.00"
    }]
  },
  {
    "code" : "710011074",
    "display" : "横隔神経電気刺激装置（電極植込キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2810000.00"
    }]
  },
  {
    "code" : "710011075",
    "display" : "横隔神経電気刺激装置（体外式パルス発生器）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1090000.00"
    }]
  },
  {
    "code" : "710011076",
    "display" : "横隔神経電気刺激装置（接続ケーブル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19100.00"
    }]
  },
  {
    "code" : "710011077",
    "display" : "経皮的左心耳閉鎖システム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1500000.00"
    }]
  },
  {
    "code" : "710011078",
    "display" : "交換用胃瘻カテーテル（小腸留置型・バンパー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26500.00"
    }]
  },
  {
    "code" : "710011079",
    "display" : "ペースメーカー（デュアルチャンバ（５型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "722000.00"
    }]
  },
  {
    "code" : "710011080",
    "display" : "ペースメーカー（トリプルチャンバ３型・４極用・自動調整機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1710000.00"
    }]
  },
  {
    "code" : "710011081",
    "display" : "放射線治療用合成吸収性材料（シート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "516000.00"
    }]
  },
  {
    "code" : "710011082",
    "display" : "経皮的卵円孔開存閉鎖セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "865000.00"
    }]
  },
  {
    "code" : "710011083",
    "display" : "ヒト自家移植組織（自家培養角膜上皮・採取・培養キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4280000.00"
    }]
  },
  {
    "code" : "710011084",
    "display" : "ヒト自家移植組織（自家培養角膜上皮・調製・移植キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470000.00"
    }]
  },
  {
    "code" : "710011085",
    "display" : "純チタン２種",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36.00"
    }]
  },
  {
    "code" : "710011086",
    "display" : "人工鼻材料（人工鼻・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "492.00"
    }]
  },
  {
    "code" : "710011087",
    "display" : "人工鼻材料（人工鼻・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1000.00"
    }]
  },
  {
    "code" : "710011088",
    "display" : "人工鼻材料（接続用材料・シール型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "675.00"
    }]
  },
  {
    "code" : "710011089",
    "display" : "人工鼻材料（接続用材料・チューブ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16800.00"
    }]
  },
  {
    "code" : "710011090",
    "display" : "人工鼻材料（接続用材料・ボタン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22100.00"
    }]
  },
  {
    "code" : "710011091",
    "display" : "人工鼻材料（呼気弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "51100.00"
    }]
  },
  {
    "code" : "710011092",
    "display" : "人工膝関節用材（大腿骨側材・片側置換用（間）・手術支援機器専用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "148000.00"
    }]
  },
  {
    "code" : "710011094",
    "display" : "人工膝関節用材（脛骨側材・片側置換用（間）・手術支援機器専用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "111000.00"
    }]
  },
  {
    "code" : "710011096",
    "display" : "頸動脈用ステントセット（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "180000.00"
    }]
  },
  {
    "code" : "710011098",
    "display" : "両室ペーシング機能付き植込型除細動器（単極又は双極・抗頻拍）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4350000.00"
    }]
  },
  {
    "code" : "710011099",
    "display" : "両室ペーシング機能付き植込型除細動器（単極又は双極・長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3460000.00"
    }]
  },
  {
    "code" : "710011100",
    "display" : "両室ペーシング機能付き植込型除細動器（４極用・抗頻拍）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4750000.00"
    }]
  },
  {
    "code" : "710011101",
    "display" : "両室ペーシング機能付き植込型除細動器（４極用・長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4130000.00"
    }]
  },
  {
    "code" : "710011102",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・メイン部分・ポリマー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1430000.00"
    }]
  },
  {
    "code" : "710011103",
    "display" : "人工鼻材料（人工鼻・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "492.00"
    }]
  },
  {
    "code" : "710011104",
    "display" : "人工鼻材料（人工鼻・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1000.00"
    }]
  },
  {
    "code" : "710011105",
    "display" : "人工鼻材料（接続用材料・シール型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "675.00"
    }]
  },
  {
    "code" : "710011106",
    "display" : "人工鼻材料（接続用材料・チューブ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16800.00"
    }]
  },
  {
    "code" : "710011107",
    "display" : "人工鼻材料（接続用材料・ボタン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22100.00"
    }]
  },
  {
    "code" : "710011108",
    "display" : "ＣＡＤ／ＣＡＭ冠用材料（４）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3280.00"
    }]
  },
  {
    "code" : "710011109",
    "display" : "人工股関節用材（骨盤側材料・ライナー・特殊型・表面特殊加工付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "76100.00"
    }]
  },
  {
    "code" : "710011110",
    "display" : "植込型脳・脊髄電気刺激装置（振戦軽減・１６極以上・自動調整付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1800000.00"
    }]
  },
  {
    "code" : "710011111",
    "display" : "脳動脈瘤治療用フローダイバーターシステム（瘤内留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1530000.00"
    }]
  },
  {
    "code" : "710011112",
    "display" : "耳管用補綴材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "43500.00"
    }]
  },
  {
    "code" : "710011113",
    "display" : "人工鼻材料（人工鼻・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "492.00"
    }]
  },
  {
    "code" : "710011114",
    "display" : "人工鼻材料（人工鼻・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1000.00"
    }]
  },
  {
    "code" : "710011115",
    "display" : "人工鼻材料（接続用材料・シール型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "675.00"
    }]
  },
  {
    "code" : "710011116",
    "display" : "人工鼻材料（接続用材料・チューブ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16800.00"
    }]
  },
  {
    "code" : "710011117",
    "display" : "人工鼻材料（接続用材料・ボタン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22100.00"
    }]
  },
  {
    "code" : "710011118",
    "display" : "人工鼻材料（呼気弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "51100.00"
    }]
  },
  {
    "code" : "710011119",
    "display" : "携帯型ディスポーザブル注入ポンプ（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3240.00"
    }]
  },
  {
    "code" : "710011120",
    "display" : "携帯型ディスポーザブル注入ポンプ（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3240.00"
    }]
  },
  {
    "code" : "710011121",
    "display" : "人工血管（短期使用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "84100.00"
    }]
  },
  {
    "code" : "710011122",
    "display" : "吸着式血液浄化用浄化器（閉塞性動脈硬化症用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "91600.00"
    }]
  },
  {
    "code" : "710011123",
    "display" : "インスリン製剤等注射用ディスポーザブル（針刺事故防止機能付加型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17.00"
    }]
  },
  {
    "code" : "710011124",
    "display" : "携帯型ディスポーザブル注入ポンプ（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3240.00"
    }]
  },
  {
    "code" : "710011125",
    "display" : "固定用内副子（プレート）（変形矯正用患者適合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "265000.00"
    }]
  },
  {
    "code" : "710011126",
    "display" : "体外式ペースメーカー用カテーテル電極（再製造・冠状静脈洞型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "44000.00"
    }]
  },
  {
    "code" : "710011127",
    "display" : "植込型舌下神経電気刺激装置",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3190000.00"
    }]
  },
  {
    "code" : "710011128",
    "display" : "脊椎スクリュー（伸展型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "110000.00"
    }]
  },
  {
    "code" : "710011129",
    "display" : "人工骨（汎用型・吸収型・綿形状）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "144000.00"
    }]
  },
  {
    "code" : "710011130",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去・１６極・変換）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1830000.00"
    }]
  },
  {
    "code" : "710011131",
    "display" : "ガイディングカテーテル（脳血管用・紡錘型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94800.00"
    }]
  },
  {
    "code" : "710011132",
    "display" : "植込型骨導補聴器（直接振動型）（インプラント・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "720000.00"
    }]
  },
  {
    "code" : "710011133",
    "display" : "植込型骨導補聴器（直接振動型）（音声信号処理装置・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "325000.00"
    }]
  },
  {
    "code" : "710011134",
    "display" : "植込型骨導補聴器（直接振動型）（オプション部品（標準型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29800.00"
    }]
  },
  {
    "code" : "710011135",
    "display" : "人工骨（汎用型・吸収型・綿形状）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "144000.00"
    }]
  },
  {
    "code" : "710011136",
    "display" : "磁性アタッチメント（磁石構造体）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7770.00"
    }]
  },
  {
    "code" : "710011137",
    "display" : "磁性アタッチメント（キーパー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2330.00"
    }]
  },
  {
    "code" : "710011138",
    "display" : "固定用金属ピン（一般用・プレート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30400.00"
    }]
  },
  {
    "code" : "710011139",
    "display" : "ペースメーカー（デュアルチャンバ（リード一体型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1070000.00"
    }]
  },
  {
    "code" : "710011140",
    "display" : "ＰＴＡバルーンカテーテル（ボディワイヤー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97100.00"
    }]
  },
  {
    "code" : "710011141",
    "display" : "ヒト自家移植組織（自家培養口腔粘膜上皮・採取・培養キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4280000.00"
    }]
  },
  {
    "code" : "710011142",
    "display" : "ヒト自家移植組織（自家培養口腔粘膜上皮・調製・移植キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470000.00"
    }]
  },
  {
    "code" : "710011143",
    "display" : "消化器内視鏡用止血材（ペプチド由来吸収性局所止血材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13200.00"
    }]
  },
  {
    "code" : "710011144",
    "display" : "脳神経減圧術用補綴材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31200.00"
    }]
  },
  {
    "code" : "710011145",
    "display" : "前立腺用インプラント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97900.00"
    }]
  },
  {
    "code" : "710011146",
    "display" : "経カテーテル人工生体弁セット（ステントグラフト付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5270000.00"
    }]
  },
  {
    "code" : "710011147",
    "display" : "レーザー光照射用ニードルカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1990.00"
    }]
  },
  {
    "code" : "710011148",
    "display" : "脊椎スクリュー（可動型）（横穴付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "97900.00"
    }]
  },
  {
    "code" : "710011149",
    "display" : "血管内塞栓促進用補綴材（脳動静脈奇形術前塞栓材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "138000.00"
    }]
  },
  {
    "code" : "710011150",
    "display" : "血管内塞栓促進用補綴材（血管内塞栓材・止血用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19400.00"
    }]
  },
  {
    "code" : "710011151",
    "display" : "血管内塞栓促進用補綴材（血管内塞栓材・動脈塞栓療法用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27600.00"
    }]
  },
  {
    "code" : "710011152",
    "display" : "血管内塞栓促進用補綴材（血管内塞栓材・動脈化学塞栓療法用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "103000.00"
    }]
  },
  {
    "code" : "710011153",
    "display" : "固定用内副子（プレート）（その他・標準・下顎骨用（患者適合型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "773000.00"
    }]
  },
  {
    "code" : "710011155",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・ペーシング・組織）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "310000.00"
    }]
  },
  {
    "code" : "710011156",
    "display" : "仙骨神経刺激装置（充電式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1060000.00"
    }]
  },
  {
    "code" : "710011158",
    "display" : "人工鼻材料（接続用材料・シール型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1150.00"
    }]
  },
  {
    "code" : "710011159",
    "display" : "人工鼻材料（接続用材料・シール型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1150.00"
    }]
  },
  {
    "code" : "710011160",
    "display" : "人工鼻材料（接続用材料・シール型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1150.00"
    }]
  },
  {
    "code" : "710011161",
    "display" : "固定用内副子（スクリュー）（その他・特殊・ボタン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9170.00"
    }]
  },
  {
    "code" : "710011162",
    "display" : "固定用内副子（プレート）（その他・標準・下顎骨用（患者適合型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "773000.00"
    }]
  },
  {
    "code" : "710011163",
    "display" : "心腔内及び大動脈デバイス用（特殊型・６５ｃｍ未満）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65900.00"
    }]
  },
  {
    "code" : "710011164",
    "display" : "心腔内及び大動脈デバイス用（特殊型・６５ｃｍ以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "84800.00"
    }]
  },
  {
    "code" : "710011165",
    "display" : "ヒト羊膜基質使用自家培養口腔粘膜上皮（採取・培養キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7940000.00"
    }]
  },
  {
    "code" : "710011166",
    "display" : "ヒト羊膜基質使用自家培養口腔粘膜上皮（調製・移植キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470000.00"
    }]
  },
  {
    "code" : "710011167",
    "display" : "前立腺組織用水蒸気デリバリーシステム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "388000.00"
    }]
  },
  {
    "code" : "710011168",
    "display" : "ヒト羊膜使用創傷被覆材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35100.00"
    }]
  },
  {
    "code" : "710011169",
    "display" : "自家皮膚細胞移植用キット・Ｓ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "836000.00"
    }]
  },
  {
    "code" : "710011170",
    "display" : "自家皮膚細胞移植用キット・Ｌ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "897000.00"
    }]
  },
  {
    "code" : "710011171",
    "display" : "血管内塞栓促進用補綴材（血管内塞栓材・液体塞栓材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "66300.00"
    }]
  },
  {
    "code" : "710011172",
    "display" : "心房中隔穿刺針（ガイドワイヤー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35400.00"
    }]
  },
  {
    "code" : "710011173",
    "display" : "心房中隔穿刺針（カニューレ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2760.00"
    }]
  },
  {
    "code" : "710011174",
    "display" : "心腔内超音波プローブ（再製造・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "205000.00"
    }]
  },
  {
    "code" : "710011175",
    "display" : "経消化管胆道ドレナージステント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "283000.00"
    }]
  },
  {
    "code" : "710011176",
    "display" : "経皮的心肺補助システム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "535000.00"
    }]
  },
  {
    "code" : "710011177",
    "display" : "３次元プリント有床義歯歯冠部用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "117"
    },
    {
      "code" : "source-8",
      "valueString" : "歯"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "59.00"
    }]
  },
  {
    "code" : "710011178",
    "display" : "３次元プリント有床義歯義歯床用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "137"
    },
    {
      "code" : "source-8",
      "valueString" : "顎"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2026.00"
    }]
  },
  {
    "code" : "720050000",
    "display" : "ダイアライザー特定積層型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5800.00"
    }]
  },
  {
    "code" : "720060000",
    "display" : "ヘモフィルター",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3750.00"
    }]
  },
  {
    "code" : "720110000",
    "display" : "持続緩徐式血液濾過器（標準型）（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27000.00"
    }]
  },
  {
    "code" : "720120000",
    "display" : "持続緩徐式血液濾過器（超低体重患者用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21400.00"
    }]
  },
  {
    "code" : "721001000",
    "display" : "膀胱瘻用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3770.00"
    }]
  },
  {
    "code" : "721002000",
    "display" : "交換用胃瘻カテーテル（胃留置型・バンパー型・ガイドワイヤーあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21700.00"
    }]
  },
  {
    "code" : "721003000",
    "display" : "交換用胃瘻カテーテル（胃留置型・バンパー型・ガイドワイヤーなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15500.00"
    }]
  },
  {
    "code" : "721004000",
    "display" : "交換用胃瘻カテーテル（胃留置型・バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7420.00"
    }]
  },
  {
    "code" : "721005000",
    "display" : "交換用胃瘻カテーテル（小腸留置型・バンパー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26500.00"
    }]
  },
  {
    "code" : "721006000",
    "display" : "交換用胃瘻カテーテル（小腸留置型・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15800.00"
    }]
  },
  {
    "code" : "721007000",
    "display" : "局所陰圧閉鎖処置用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18.00"
    }]
  },
  {
    "code" : "721008000",
    "display" : "陰圧創傷治療用カートリッジ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19800.00"
    }]
  },
  {
    "code" : "721009000",
    "display" : "体外式ペースメーカー用カテーテル電極（再製造・房室弁輪部型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "89800.00"
    }]
  },
  {
    "code" : "721010000",
    "display" : "経皮的挿入用カニューレ（成人・先端強化型・ダブルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186000.00"
    }]
  },
  {
    "code" : "721011000",
    "display" : "経皮的挿入用カニューレ（小児・先端強化型・ダブルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186000.00"
    }]
  },
  {
    "code" : "721012000",
    "display" : "血管形成用カテーテル（エキシマレーザー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "219000.00"
    }]
  },
  {
    "code" : "721013000",
    "display" : "経皮的動脈管閉鎖セット（動脈管内留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "416000.00"
    }]
  },
  {
    "code" : "721014000",
    "display" : "人工顎関節用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1110000.00"
    }]
  },
  {
    "code" : "721015000",
    "display" : "人工顎関節用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1110000.00"
    }]
  },
  {
    "code" : "721016000",
    "display" : "ＣＡＤ／ＣＡＭ冠用材料（１）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1690.00"
    }]
  },
  {
    "code" : "721016001",
    "display" : "ＣＡＤ／ＣＡＭ冠用材料（５）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6150.00"
    }]
  },
  {
    "code" : "721017000",
    "display" : "血管形成用カテーテル（切削吸引型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "242000.00"
    }]
  },
  {
    "code" : "721018000",
    "display" : "腹膜透析用カテーテル（長期留置型・補強部なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "45400.00"
    }]
  },
  {
    "code" : "721019000",
    "display" : "デンプン由来吸収性局所止血材（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12600.00"
    }]
  },
  {
    "code" : "721020000",
    "display" : "デンプン由来吸収性局所止血材（織布型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "721020001",
    "display" : "半導体レーザー用プローブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "229000.00"
    }]
  },
  {
    "code" : "721020002",
    "display" : "レーザー光照射用ニードルカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1990.00"
    }]
  },
  {
    "code" : "724060000",
    "display" : "血漿交換用ディスポーザブル選択的血漿成分吸着器（劇症肝炎用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "117000.00"
    }]
  },
  {
    "code" : "724070000",
    "display" : "吸着式血液浄化器（肝性昏睡・薬物）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "144000.00"
    }]
  },
  {
    "code" : "724230000",
    "display" : "輸血用血液フィルター（微小凝集塊除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2500.00"
    }]
  },
  {
    "code" : "724380000",
    "display" : "デキストラノマー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "145.00"
    }]
  },
  {
    "code" : "724390000",
    "display" : "微線維性コラーゲン（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12900.00"
    }]
  },
  {
    "code" : "724560000",
    "display" : "血漿交換用ディスポーザブル選択的血漿成分吸着器（劇症肝炎用以外）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "83600.00"
    }]
  },
  {
    "code" : "724950000",
    "display" : "鼻孔プロテーゼ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3850.00"
    }]
  },
  {
    "code" : "725030000",
    "display" : "ゼラチンスポンジ止血材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1240.00"
    }]
  },
  {
    "code" : "725200000",
    "display" : "輸血用血液フィルター（赤血球製剤用白血球除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2850.00"
    }]
  },
  {
    "code" : "725210000",
    "display" : "輸血用血液フィルター（血小板製剤用白血球除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3340.00"
    }]
  },
  {
    "code" : "726130000",
    "display" : "脳深部刺激装置用リードセット（４極用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "224000.00"
    }]
  },
  {
    "code" : "726190000",
    "display" : "組織拡張器（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "32600.00"
    }]
  },
  {
    "code" : "726450000",
    "display" : "副木（ハローベスト（ベスト部分））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "253000.00"
    }]
  },
  {
    "code" : "726690000",
    "display" : "内視鏡的食道静脈瘤結紮セット（単発式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15400.00"
    }]
  },
  {
    "code" : "727420000",
    "display" : "機械弁",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "659000.00"
    }]
  },
  {
    "code" : "727430000",
    "display" : "生体弁（異種大動脈弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "779000.00"
    }]
  },
  {
    "code" : "727450000",
    "display" : "弁付きグラフト（生体弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "825000.00"
    }]
  },
  {
    "code" : "727470000",
    "display" : "人工弁輪・僧帽弁・三尖弁兼用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "225000.00"
    }]
  },
  {
    "code" : "727610000",
    "display" : "ＩＡＢＰカテ標準型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "150000.00"
    }]
  },
  {
    "code" : "727620000",
    "display" : "ＩＡＢＰカテ末梢循環温存型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "113000.00"
    }]
  },
  {
    "code" : "727630000",
    "display" : "ＩＡＢＰカテセンサー内蔵型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "174000.00"
    }]
  },
  {
    "code" : "727640000",
    "display" : "ＩＡＢＰカテ小児用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "202000.00"
    }]
  },
  {
    "code" : "727820000",
    "display" : "吸着式血液浄化器（エンドトキシン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "362000.00"
    }]
  },
  {
    "code" : "727850000",
    "display" : "下大静脈留置フィルターセット（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "156000.00"
    }]
  },
  {
    "code" : "728040000",
    "display" : "３管分離逆止弁付バルーン直腸カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1120.00"
    }]
  },
  {
    "code" : "728100000",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（熱・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "105000.00"
    }]
  },
  {
    "code" : "728140000",
    "display" : "真皮欠損用グラフト",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "452.00"
    }]
  },
  {
    "code" : "728370000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（２）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "561.00"
    }]
  },
  {
    "code" : "728380000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅・２管（３）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1650.00"
    }]
  },
  {
    "code" : "728390000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（特定（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "741.00"
    }]
  },
  {
    "code" : "728400000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（特定（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2060.00"
    }]
  },
  {
    "code" : "728490000",
    "display" : "血管内超音波プローブ（標準・太径）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "52200.00"
    }]
  },
  {
    "code" : "728500000",
    "display" : "血管内超音波プローブ（標準・細径）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65400.00"
    }]
  },
  {
    "code" : "728510000",
    "display" : "血管内超音波プローブ（バルーン付・太径）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "173000.00"
    }]
  },
  {
    "code" : "728520000",
    "display" : "血管内超音波プローブ（バルーン付・細径）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "183000.00"
    }]
  },
  {
    "code" : "728550000",
    "display" : "血管造影用カテーテル（バルーン型（１）・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13400.00"
    }]
  },
  {
    "code" : "728560000",
    "display" : "血管造影用カテーテル（バルーン型（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30200.00"
    }]
  },
  {
    "code" : "728580000",
    "display" : "血管造影用カテーテル（心臓マルチパーパス型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2920.00"
    }]
  },
  {
    "code" : "728690000",
    "display" : "冠動脈造影用センサー付ガイドワイヤー（フローセンサー型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "158000.00"
    }]
  },
  {
    "code" : "728720000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233.00"
    }]
  },
  {
    "code" : "728730000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（２）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "561.00"
    }]
  },
  {
    "code" : "728740000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（２管一般（３）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1650.00"
    }]
  },
  {
    "code" : "728750000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（特定（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "741.00"
    }]
  },
  {
    "code" : "728760000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（特定（２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2060.00"
    }]
  },
  {
    "code" : "728790000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（圧迫止血）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4610.00"
    }]
  },
  {
    "code" : "728890000",
    "display" : "固定用内副子（スクリュー）（一般（生体用合金１）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5970.00"
    }]
  },
  {
    "code" : "728900000",
    "display" : "固定用内副子（スクリュー）（一般（生体用合金２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1530.00"
    }]
  },
  {
    "code" : "728920000",
    "display" : "固定用内副子（スクリュー）（中空スクリュー・Ｓ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17500.00"
    }]
  },
  {
    "code" : "728930000",
    "display" : "固定用内副子（スクリュー）（中空スクリュー・Ｌ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24400.00"
    }]
  },
  {
    "code" : "728970000",
    "display" : "固定用内副子（プレート）（ストレート（生体用合金１・Ｓ））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19600.00"
    }]
  },
  {
    "code" : "728980000",
    "display" : "固定用内副子（プレート）（ストレート（生体用合金１・Ｌ））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27300.00"
    }]
  },
  {
    "code" : "728990000",
    "display" : "固定用内副子（プレート）（ストレート（生体用合金２・Ｓ））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3560.00"
    }]
  },
  {
    "code" : "729000000",
    "display" : "固定用内副子（プレート）（ストレート（生体用合金２・Ｌ））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8290.00"
    }]
  },
  {
    "code" : "729010000",
    "display" : "固定用内副子（プレート）（有角（生体用合金１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36100.00"
    }]
  },
  {
    "code" : "729020000",
    "display" : "固定用内副子（プレート）（有角（生体用合金２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29400.00"
    }]
  },
  {
    "code" : "729030000",
    "display" : "固定用内副子（プレート）（骨端用（生体用合金１）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "70000.00"
    }]
  },
  {
    "code" : "729040000",
    "display" : "固定用内副子（プレート）（骨端用（生体用合金２））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29900.00"
    }]
  },
  {
    "code" : "729060000",
    "display" : "大腿骨外側固定用内副子（つばなしプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "51300.00"
    }]
  },
  {
    "code" : "729080000",
    "display" : "大腿骨外側固定用内副子（つばつきプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "86700.00"
    }]
  },
  {
    "code" : "729100000",
    "display" : "大腿骨外側固定用内副子（ラグスクリュー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "28200.00"
    }]
  },
  {
    "code" : "729120000",
    "display" : "大腿骨外側固定用内副子（スライディングラグ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25400.00"
    }]
  },
  {
    "code" : "729130000",
    "display" : "大腿骨外側固定用内副子（圧迫固定スクリュー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6900.00"
    }]
  },
  {
    "code" : "729180000",
    "display" : "固定用内副子用ナット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "466.00"
    }]
  },
  {
    "code" : "729200000",
    "display" : "脊椎ロッド（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36400.00"
    }]
  },
  {
    "code" : "729240000",
    "display" : "脊椎プレート（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36400.00"
    }]
  },
  {
    "code" : "729280000",
    "display" : "椎体フック",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63100.00"
    }]
  },
  {
    "code" : "729360000",
    "display" : "脊椎コネクター",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36800.00"
    }]
  },
  {
    "code" : "729380000",
    "display" : "トランスバース固定器",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "59300.00"
    }]
  },
  {
    "code" : "729400000",
    "display" : "椎体ステープル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34600.00"
    }]
  },
  {
    "code" : "729430000",
    "display" : "人工内耳用インプラント（電極及び受信－刺激器）・標準型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1650000.00"
    }]
  },
  {
    "code" : "729440000",
    "display" : "人工内耳用音声信号処理装置（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "933000.00"
    }]
  },
  {
    "code" : "729450000",
    "display" : "人工内耳用ヘッドセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63660.00"
    }]
  },
  {
    "code" : "729480000",
    "display" : "食道静脈瘤硬化療法用穿刺針",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3690.00"
    }]
  },
  {
    "code" : "729490000",
    "display" : "食道静脈瘤硬化療法用内視鏡固定用バルーン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7200.00"
    }]
  },
  {
    "code" : "729500000",
    "display" : "食道静脈瘤硬化療法用止血バルーン",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4370.00"
    }]
  },
  {
    "code" : "729510000",
    "display" : "食道静脈瘤硬化療法用ガイドチューブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34200.00"
    }]
  },
  {
    "code" : "729520000",
    "display" : "内視鏡的食道静脈瘤結紮セット（連発式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24600.00"
    }]
  },
  {
    "code" : "729560000",
    "display" : "植込型除細動器用カテーテル電極（シングル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "538000.00"
    }]
  },
  {
    "code" : "729570000",
    "display" : "植込型除細動器用カテーテル電極（マルチ（一式））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "199000.00"
    }]
  },
  {
    "code" : "729610000",
    "display" : "送脱血カニューレ（成人・シングル標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4620.00"
    }]
  },
  {
    "code" : "729620000",
    "display" : "送脱血カニューレ（成人・シングル強化）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6770.00"
    }]
  },
  {
    "code" : "729630000",
    "display" : "送脱血カニューレ（成人・２段標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8640.00"
    }]
  },
  {
    "code" : "729640000",
    "display" : "送脱血カニューレ（成人・２段強化）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8190.00"
    }]
  },
  {
    "code" : "729650000",
    "display" : "心筋保護用カニューレ（成人・ルート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3950.00"
    }]
  },
  {
    "code" : "729660000",
    "display" : "心筋保護用カニューレ（成人・コロナリー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5890.00"
    }]
  },
  {
    "code" : "729670000",
    "display" : "心筋保護用カニューレ（成人・レトロ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19000.00"
    }]
  },
  {
    "code" : "729680000",
    "display" : "ベントカテーテル（成人・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3350.00"
    }]
  },
  {
    "code" : "729690000",
    "display" : "経皮的挿入用カニューレ（成人・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "37000.00"
    }]
  },
  {
    "code" : "729700000",
    "display" : "生体適合性付加（加算）（送脱血・心筋保護・ベント）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1600.00"
    }]
  },
  {
    "code" : "729710000",
    "display" : "生体適合性付加（加算）（経皮的挿入）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3500.00"
    }]
  },
  {
    "code" : "729780000",
    "display" : "眼科学的検査用インスタントフィルム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "6"
    },
    {
      "code" : "source-8",
      "valueString" : "枚"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "729870000",
    "display" : "吸着型血液浄化器（β２－ミクログロブリン除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21500.00"
    }]
  },
  {
    "code" : "729880000",
    "display" : "経カテーテル人工生体弁セット（バルーン拡張・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4730000.00"
    }]
  },
  {
    "code" : "729890000",
    "display" : "体外フォトフェレーシスキット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "189000.00"
    }]
  },
  {
    "code" : "729900000",
    "display" : "植込型脳・脊髄電気刺激装置（振戦軽減・１６極・充・自動調整付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2320000.00"
    }]
  },
  {
    "code" : "729910000",
    "display" : "腱再生誘導材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "257000.00"
    }]
  },
  {
    "code" : "729920000",
    "display" : "前立腺組織用高圧水噴射システム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "344000.00"
    }]
  },
  {
    "code" : "729920001",
    "display" : "血管造影用マイクロカテーテル（気管支バルブ治療用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48900.00"
    }]
  },
  {
    "code" : "729920002",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去・１６極・充・自動調整付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2260000.00"
    }]
  },
  {
    "code" : "729920003",
    "display" : "ガイディングカテーテル（気管支用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "90300.00"
    }]
  },
  {
    "code" : "729920004",
    "display" : "血管内異物除去用カテーテル（リード一体型ペースメーカー抜去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "434000.00"
    }]
  },
  {
    "code" : "729920005",
    "display" : "気管支用バルブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "313000.00"
    }]
  },
  {
    "code" : "729920006",
    "display" : "組織代用人工繊維布（心血管系用・心血管修復パッチ・先天性心疾患）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3640.00"
    }]
  },
  {
    "code" : "729920007",
    "display" : "ガイディングカテーテル（脳血管用・橈骨動脈穿刺対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63200.00"
    }]
  },
  {
    "code" : "729920011",
    "display" : "血管造影用カテーテル（脳血管・腹部血管専用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2460.00"
    }]
  },
  {
    "code" : "729920012",
    "display" : "血管造影用カテーテル（バルーン型（１）・脳血管・腹部血管専用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19300.00"
    }]
  },
  {
    "code" : "729920013",
    "display" : "腎瘻・膀胱瘻用材料（ダイレーター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2140.00"
    }]
  },
  {
    "code" : "729920014",
    "display" : "経皮・内視鏡的胆管ドレナージ用材料（ダイレーター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2310.00"
    }]
  },
  {
    "code" : "729920015",
    "display" : "副木（軟化成形使用型・シート状）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1380.00"
    }]
  },
  {
    "code" : "729920016",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステム（間）・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "137000.00"
    }]
  },
  {
    "code" : "729920017",
    "display" : "固定用内副子（プレート）（その他・特殊・胸骨挙上用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "176000.00"
    }]
  },
  {
    "code" : "729920018",
    "display" : "脊椎ロッド（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36500.00"
    }]
  },
  {
    "code" : "729920019",
    "display" : "脊椎スクリュー（可動型）（低侵襲手術専用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "79100.00"
    }]
  },
  {
    "code" : "729920020",
    "display" : "カスタムメイド人工骨プレート（メッシュ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "799000.00"
    }]
  },
  {
    "code" : "729920021",
    "display" : "髄内釘（横止めスクリュー・大腿骨頸部型・横穴付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34000.00"
    }]
  },
  {
    "code" : "729920022",
    "display" : "髄内釘（横止めスクリュー・両端ねじ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15000.00"
    }]
  },
  {
    "code" : "729920023",
    "display" : "人工骨（専用型・椎体固定用・１椎体用・可変式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "149000.00"
    }]
  },
  {
    "code" : "729920024",
    "display" : "植込型輸液ポンプ用髄腔カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "102000.00"
    }]
  },
  {
    "code" : "729920025",
    "display" : "経皮的脳血管形成術用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "96100.00"
    }]
  },
  {
    "code" : "729920026",
    "display" : "末梢血管用ステントセット（橈骨動脈穿刺対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "234000.00"
    }]
  },
  {
    "code" : "729920027",
    "display" : "オクリュージョンカテーテル（上大静脈止血対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "43300.00"
    }]
  },
  {
    "code" : "729920028",
    "display" : "植込型心電図記録計",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "388000.00"
    }]
  },
  {
    "code" : "729920029",
    "display" : "ニコチン依存症治療補助アプリ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24000.00"
    }]
  },
  {
    "code" : "729920030",
    "display" : "高血圧症治療補助アプリ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7010.00"
    }]
  },
  {
    "code" : "729990000",
    "display" : "血栓除去用カテーテル（経皮的血栓除去用・破砕吸引型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "540000.00"
    }]
  },
  {
    "code" : "729990001",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・メイン部分・可動型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1490000.00"
    }]
  },
  {
    "code" : "730090000",
    "display" : "テクネシウム９９ｍガス吸入装置用患者吸入セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5900.00"
    }]
  },
  {
    "code" : "730560000",
    "display" : "末梢血管用ステントセット（一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "159000.00"
    }]
  },
  {
    "code" : "730660000",
    "display" : "植込型除細動器（３型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2580000.00"
    }]
  },
  {
    "code" : "730700000",
    "display" : "特殊カテーテル（切削型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "202000.00"
    }]
  },
  {
    "code" : "730720000",
    "display" : "涙点プラグ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3900.00"
    }]
  },
  {
    "code" : "730730000",
    "display" : "冠動脈狭窄部貫通用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36400.00"
    }]
  },
  {
    "code" : "730800000",
    "display" : "ダイアライザー特定積層型（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5800.00"
    }]
  },
  {
    "code" : "730810000",
    "display" : "吸着型血液浄化器（β２－ミクログロブリン除去用）（在宅）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21500.00"
    }]
  },
  {
    "code" : "730840000",
    "display" : "合成吸収性癒着防止材（シート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "169.00"
    }]
  },
  {
    "code" : "731150000",
    "display" : "経皮的血管形成術用穿刺部止血材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "28400.00"
    }]
  },
  {
    "code" : "732010000",
    "display" : "血管内視鏡カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "161000.00"
    }]
  },
  {
    "code" : "732030000",
    "display" : "白血球吸着用材料（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "113000.00"
    }]
  },
  {
    "code" : "732040000",
    "display" : "副鼻腔炎治療用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3220.00"
    }]
  },
  {
    "code" : "732060000",
    "display" : "植込型脳・脊髄電気刺激装置（疼痛除去用）（４極又８極用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1430000.00"
    }]
  },
  {
    "code" : "732070000",
    "display" : "植込型脳・脊髄電気刺激装置（振戦軽減用）（４極用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1260000.00"
    }]
  },
  {
    "code" : "732080000",
    "display" : "脳波測定用頭蓋内電極（硬膜下電極（１０極以下））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "47200.00"
    }]
  },
  {
    "code" : "732090000",
    "display" : "脳波測定用頭蓋内電極（硬膜下電極（１１極以上））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "89200.00"
    }]
  },
  {
    "code" : "732100000",
    "display" : "脳波測定用頭蓋内電極（深部電極）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "37200.00"
    }]
  },
  {
    "code" : "732120000",
    "display" : "人工内耳用音声信号処理装置（標準型・耳掛け型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "996660.00"
    }]
  },
  {
    "code" : "732530000",
    "display" : "ペースメーカー（シングルチャンバ・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "388000.00"
    }]
  },
  {
    "code" : "732590000",
    "display" : "ＰＴＣＡ用カテーテル（一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26200.00"
    }]
  },
  {
    "code" : "732600000",
    "display" : "ＰＴＣＡ用カテーテル（インフュージョン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "157000.00"
    }]
  },
  {
    "code" : "732610000",
    "display" : "ＰＴＣＡ用カテーテル（パーフュージョン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "146000.00"
    }]
  },
  {
    "code" : "732620000",
    "display" : "ＰＴＣＡ用カテーテル（カッティング型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "110000.00"
    }]
  },
  {
    "code" : "732650000",
    "display" : "食道用ステント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "126000.00"
    }]
  },
  {
    "code" : "732670000",
    "display" : "腹膜透析液交換セット（交換キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "554.00"
    }]
  },
  {
    "code" : "732680000",
    "display" : "腹膜透析液交換セット（回路・Ｙセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "884.00"
    }]
  },
  {
    "code" : "732690000",
    "display" : "腹膜透析液交換セット（回路・ＡＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470.00"
    }]
  },
  {
    "code" : "732700000",
    "display" : "腹膜透析液交換セット（回路・ＩＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1040.00"
    }]
  },
  {
    "code" : "732730000",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引有・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4020.00"
    }]
  },
  {
    "code" : "732740000",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引有・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5690.00"
    }]
  },
  {
    "code" : "732750000",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引無・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3800.00"
    }]
  },
  {
    "code" : "732760000",
    "display" : "気管切開後留置用チューブ（在宅）（カフ付チューブ吸引無・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6080.00"
    }]
  },
  {
    "code" : "732770000",
    "display" : "気管切開後留置用チューブ（在宅）（カフなし気管切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4080.00"
    }]
  },
  {
    "code" : "732780000",
    "display" : "気管切開後留置用チューブ（在宅）（輪状甲状膜切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "732790000",
    "display" : "気管切開後留置用チューブ（在宅）（保持用気管切開チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6140.00"
    }]
  },
  {
    "code" : "732800000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "183.00"
    }]
  },
  {
    "code" : "732820000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・経腸栄養用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1600.00"
    }]
  },
  {
    "code" : "732830000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2110.00"
    }]
  },
  {
    "code" : "732840000",
    "display" : "栄養用ディスポカテ（在宅）（腸瘻用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3870.00"
    }]
  },
  {
    "code" : "732850000",
    "display" : "動脈圧モニターカテ肺動脈用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14000.00"
    }]
  },
  {
    "code" : "732860000",
    "display" : "動脈圧モニターカテ末梢動脈用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2120.00"
    }]
  },
  {
    "code" : "732870000",
    "display" : "冠状静脈洞内血液採取用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3270.00"
    }]
  },
  {
    "code" : "732880000",
    "display" : "サーモダイリューション用カテーテル（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9790.00"
    }]
  },
  {
    "code" : "732890000",
    "display" : "サーモダイリューション用カテーテル（標準型・ルーメン有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13700.00"
    }]
  },
  {
    "code" : "732900000",
    "display" : "サーモダイリューション用カテーテル（モニター機能有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "52400.00"
    }]
  },
  {
    "code" : "732910000",
    "display" : "サーモダイリューション用カテーテル（ペーシング機能有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "37100.00"
    }]
  },
  {
    "code" : "732940000",
    "display" : "サーモダイリューション用カテーテル（出量測定有・モニター有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "51100.00"
    }]
  },
  {
    "code" : "732950000",
    "display" : "サーモダイリューション用カテーテル（出量測定有・モニター無）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "41100.00"
    }]
  },
  {
    "code" : "732960000",
    "display" : "サーモダイリューション用カテーテル（一側肺動脈閉塞試験機能有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "74600.00"
    }]
  },
  {
    "code" : "732970000",
    "display" : "血管造影用マイクロカテーテル（アプローチ型・ブレード有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36100.00"
    }]
  },
  {
    "code" : "732980000",
    "display" : "血管造影用マイクロカテーテル（アプローチ型・ブレード無）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35800.00"
    }]
  },
  {
    "code" : "732990000",
    "display" : "血管造影用マイクロカテーテル（造影能強化型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29600.00"
    }]
  },
  {
    "code" : "733010000",
    "display" : "血管造影用マイクロカテーテル（デタッチャブルコイル用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48300.00"
    }]
  },
  {
    "code" : "733020000",
    "display" : "血管造影用マイクロカテーテル（フローダイレクト）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "64300.00"
    }]
  },
  {
    "code" : "733030000",
    "display" : "心臓造影用センサー付カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "113000.00"
    }]
  },
  {
    "code" : "733040000",
    "display" : "冠動脈造影用センサー付ガイドワイヤー（コンビネーション型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "211000.00"
    }]
  },
  {
    "code" : "733050000",
    "display" : "弁拡張用カテーテル用ガイドワイヤー（ガイドワイヤー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24400.00"
    }]
  },
  {
    "code" : "733060000",
    "display" : "弁拡張用カテーテル用ガイドワイヤー（僧帽弁誘導用スタイレット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24500.00"
    }]
  },
  {
    "code" : "733080000",
    "display" : "中心静脈用カテーテル（標準・マルチルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7210.00"
    }]
  },
  {
    "code" : "733100000",
    "display" : "中心静脈用カテーテル（抗血栓性型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2290.00"
    }]
  },
  {
    "code" : "733110000",
    "display" : "中心静脈用カテーテル（極細型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7490.00"
    }]
  },
  {
    "code" : "733120000",
    "display" : "中心静脈用カテーテル（カフ付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20000.00"
    }]
  },
  {
    "code" : "733130000",
    "display" : "涙液・涙道シリコンチューブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18300.00"
    }]
  },
  {
    "code" : "733140000",
    "display" : "脳・脊髄腔用カニューレ（排液用（皮下・硬膜外用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2810.00"
    }]
  },
  {
    "code" : "733150000",
    "display" : "脳・脊髄腔用カニューレ（排液用・頭蓋内用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6130.00"
    }]
  },
  {
    "code" : "733160000",
    "display" : "脳・脊髄腔用カニューレ（排液用・脊髄クモ膜下腔用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11200.00"
    }]
  },
  {
    "code" : "733170000",
    "display" : "脳・脊髄腔用カニューレ（脳圧測定用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "98000.00"
    }]
  },
  {
    "code" : "733180000",
    "display" : "套管針カテーテル（シングルルーメン・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1980.00"
    }]
  },
  {
    "code" : "733190000",
    "display" : "套管針カテーテル（シングルルーメン・細径穿刺針型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5150.00"
    }]
  },
  {
    "code" : "733200000",
    "display" : "套管針カテーテル（ダブルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2540.00"
    }]
  },
  {
    "code" : "733210000",
    "display" : "套管針カテーテル（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48000.00"
    }]
  },
  {
    "code" : "733220000",
    "display" : "栄養カテーテル（経鼻用・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "183.00"
    }]
  },
  {
    "code" : "733240000",
    "display" : "栄養カテーテル（経鼻用・経腸栄養用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1600.00"
    }]
  },
  {
    "code" : "733250000",
    "display" : "栄養カテーテル（経鼻用・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2110.00"
    }]
  },
  {
    "code" : "733260000",
    "display" : "栄養カテーテル（腸瘻用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3870.00"
    }]
  },
  {
    "code" : "733270000",
    "display" : "気管内チューブ（カフあり・カフ上部吸引機能あり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2610.00"
    }]
  },
  {
    "code" : "733280000",
    "display" : "気管内チューブ（カフあり・カフ上部吸引機能なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "569.00"
    }]
  },
  {
    "code" : "733290000",
    "display" : "気管内チューブ（カフなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "606.00"
    }]
  },
  {
    "code" : "733300000",
    "display" : "胃管カテーテル（シングルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "88.00"
    }]
  },
  {
    "code" : "733310000",
    "display" : "胃管カテーテル（ダブルルーメン・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "447.00"
    }]
  },
  {
    "code" : "733320000",
    "display" : "胃管カテーテル（ダブルルーメン・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1510.00"
    }]
  },
  {
    "code" : "733330000",
    "display" : "胃管カテーテル（マグネット付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6250.00"
    }]
  },
  {
    "code" : "733340000",
    "display" : "吸引留置カテーテル（能動吸引型・胸腔用・一般型・軟質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1700.00"
    }]
  },
  {
    "code" : "733350000",
    "display" : "吸引留置カテーテル（能動吸引型・胸腔用・一般型・硬質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1150.00"
    }]
  },
  {
    "code" : "733360000",
    "display" : "吸引留置カテーテル（能動吸引型・胸腔用・抗血栓性）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2730.00"
    }]
  },
  {
    "code" : "733370000",
    "display" : "吸引留置カテーテル（能動吸引型（心嚢・縦隔穿刺用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11400.00"
    }]
  },
  {
    "code" : "733380000",
    "display" : "吸引留置カテーテル（能動吸引型・肺全摘術後用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35000.00"
    }]
  },
  {
    "code" : "733390000",
    "display" : "吸引留置カテーテル（能動吸引型・創部用・軟質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4210.00"
    }]
  },
  {
    "code" : "733400000",
    "display" : "吸引留置カテーテル（能動吸引型・創部用・硬質型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4060.00"
    }]
  },
  {
    "code" : "733410000",
    "display" : "吸引留置カテーテル（能動吸引型・サンプドレーン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2520.00"
    }]
  },
  {
    "code" : "733420000",
    "display" : "吸引留置カテーテル（受動吸引型・チューブドレーン・フィルム型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "264.00"
    }]
  },
  {
    "code" : "733430000",
    "display" : "吸引留置カテーテル（受動吸引型・チューブドレーン・チューブ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "897.00"
    }]
  },
  {
    "code" : "733440000",
    "display" : "吸引留置カテーテル（受動吸引型・胆膵用・胆管チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2000.00"
    }]
  },
  {
    "code" : "733450000",
    "display" : "吸引留置カテーテル（受動吸引型・胆膵用・胆嚢管チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12700.00"
    }]
  },
  {
    "code" : "733460000",
    "display" : "吸引留置カテーテル（受動吸引型・胆膵用・膵管チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5800.00"
    }]
  },
  {
    "code" : "733480000",
    "display" : "イレウス用ロングチューブ（標準型・経鼻挿入型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22500.00"
    }]
  },
  {
    "code" : "733490000",
    "display" : "イレウス用ロングチューブ（標準型・経肛門挿入型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42300.00"
    }]
  },
  {
    "code" : "733500000",
    "display" : "イレウス用ロングチューブ（スプリント機能付加型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36100.00"
    }]
  },
  {
    "code" : "733570000",
    "display" : "経鼓膜換気チューブ（短期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4010.00"
    }]
  },
  {
    "code" : "733580000",
    "display" : "経鼓膜換気チューブ（長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2300.00"
    }]
  },
  {
    "code" : "733640000",
    "display" : "胆道ステントセット（一般型・永久留置型・ステント・ロング）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "92100.00"
    }]
  },
  {
    "code" : "733650000",
    "display" : "胆道ステントセット（一般型・永久留置型・ステント・ショート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "78900.00"
    }]
  },
  {
    "code" : "733660000",
    "display" : "胆道ステントセット（一般型・永久留置型・デリバリーシステム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25400.00"
    }]
  },
  {
    "code" : "733670000",
    "display" : "胆道ステントセット（一般型・一時留置型・ステント）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3860.00"
    }]
  },
  {
    "code" : "733680000",
    "display" : "胆道ステントセット（一般型・一時留置型・デリバリーシステム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13100.00"
    }]
  },
  {
    "code" : "733690000",
    "display" : "胆道ステントセット（自動・永久（標準型）・カバー有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "220000.00"
    }]
  },
  {
    "code" : "733700000",
    "display" : "胆道ステントセット（自動・永久（標準型）・カバー無）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "209000.00"
    }]
  },
  {
    "code" : "733710000",
    "display" : "胆道ステントセット（自動装着システム付・一時留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36300.00"
    }]
  },
  {
    "code" : "733720000",
    "display" : "尿管ステントセット（一般型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13200.00"
    }]
  },
  {
    "code" : "733730000",
    "display" : "尿管ステントセット（一般型・異物付着防止型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22700.00"
    }]
  },
  {
    "code" : "733740000",
    "display" : "尿管ステントセット（外瘻用・腎盂留置型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7700.00"
    }]
  },
  {
    "code" : "733750000",
    "display" : "尿管ステントセット（外瘻用・腎盂留置型・異物付着防止型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29600.00"
    }]
  },
  {
    "code" : "733760000",
    "display" : "尿管ステントセット（外瘻用・尿管留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1920.00"
    }]
  },
  {
    "code" : "733770000",
    "display" : "尿管ステントセット（エンドパイロトミー用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21600.00"
    }]
  },
  {
    "code" : "733810000",
    "display" : "交換用胃瘻カテーテル（胃留置型・バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7420.00"
    }]
  },
  {
    "code" : "733820000",
    "display" : "交換用胃瘻カテーテル（小腸留置型・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15800.00"
    }]
  },
  {
    "code" : "733830000",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引有・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4020.00"
    }]
  },
  {
    "code" : "733840000",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引有・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5690.00"
    }]
  },
  {
    "code" : "733850000",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引無・一重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3800.00"
    }]
  },
  {
    "code" : "733860000",
    "display" : "気管切開後留置用チューブ（一般・カフ付き・吸引無・二重管）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6080.00"
    }]
  },
  {
    "code" : "733870000",
    "display" : "気管切開後留置用チューブ（一般・カフなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4080.00"
    }]
  },
  {
    "code" : "733880000",
    "display" : "気管切開後留置用チューブ（輪状甲状膜切開）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2030.00"
    }]
  },
  {
    "code" : "733890000",
    "display" : "気管切開後留置用チューブ（保持用気管切開）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6140.00"
    }]
  },
  {
    "code" : "733930000",
    "display" : "緊急時ブラッドアクセス用留置カテーテル（シングル・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7910.00"
    }]
  },
  {
    "code" : "733940000",
    "display" : "緊急時ブラッドアクセス用留置カテーテル（シングル・交換用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1870.00"
    }]
  },
  {
    "code" : "733950000",
    "display" : "緊急時ブラッドアクセス用留置カテーテル（ダブル以上・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14300.00"
    }]
  },
  {
    "code" : "733970000",
    "display" : "緊急時ブラッドアクセス用留置カテーテル（ダブル以上・カフ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42400.00"
    }]
  },
  {
    "code" : "733980000",
    "display" : "血漿交換用血漿分離器",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30200.00"
    }]
  },
  {
    "code" : "733990000",
    "display" : "血漿交換用血漿成分分離器",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23700.00"
    }]
  },
  {
    "code" : "734000000",
    "display" : "腹膜透析用接続チューブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12800.00"
    }]
  },
  {
    "code" : "734010000",
    "display" : "腹膜透析用カテーテル（長期留置型・補強部あり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "96100.00"
    }]
  },
  {
    "code" : "734030000",
    "display" : "腹膜透析用カテーテル（緊急留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "825.00"
    }]
  },
  {
    "code" : "734040000",
    "display" : "副木（軟化成形使用型（手指・足指用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1380.00"
    }]
  },
  {
    "code" : "734050000",
    "display" : "副木（軟化成形使用型・上肢用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1770.00"
    }]
  },
  {
    "code" : "734060000",
    "display" : "副木（軟化成形使用型・下肢用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4700.00"
    }]
  },
  {
    "code" : "734070000",
    "display" : "副木（軟化成形使用型・鼻骨用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1030.00"
    }]
  },
  {
    "code" : "734080000",
    "display" : "副木（形状賦形型（手指・足指用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "118.00"
    }]
  },
  {
    "code" : "734090000",
    "display" : "副木（形状賦形型・上肢用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "410.00"
    }]
  },
  {
    "code" : "734100000",
    "display" : "副木（形状賦形型・下肢用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "648.00"
    }]
  },
  {
    "code" : "734110000",
    "display" : "副木（形状賦形型・鼻骨用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5140.00"
    }]
  },
  {
    "code" : "734120000",
    "display" : "副木（ヒール）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "362.00"
    }]
  },
  {
    "code" : "734170000",
    "display" : "固定用内副子（スクリュー）（その他・標準・小型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2930.00"
    }]
  },
  {
    "code" : "734200000",
    "display" : "固定用内副子（スクリュー）（その他・特殊・座金型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21500.00"
    }]
  },
  {
    "code" : "734210000",
    "display" : "固定用内副子（スクリュー）（その他・両ねじ・大腿骨頸部用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "78700.00"
    }]
  },
  {
    "code" : "734220000",
    "display" : "固定用内副子（スクリュー）（その他・特殊・両ねじ・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "32300.00"
    }]
  },
  {
    "code" : "734240000",
    "display" : "固定用内副子（プレート）（その他・標準・ストレート型・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20800.00"
    }]
  },
  {
    "code" : "734280000",
    "display" : "固定用内副子（プレート）（その他・標準・メッシュ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "53400.00"
    }]
  },
  {
    "code" : "734330000",
    "display" : "固定用内副子（プレート）（その他・標準・顎関節用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115000.00"
    }]
  },
  {
    "code" : "734340000",
    "display" : "固定用内副子（プレート）（その他・標準・バーホール型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11800.00"
    }]
  },
  {
    "code" : "734350000",
    "display" : "固定用内副子（プレート）（その他・標準・クランプ型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "18400.00"
    }]
  },
  {
    "code" : "734360000",
    "display" : "固定用内副子（プレート）（その他・特殊・骨延長用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "116000.00"
    }]
  },
  {
    "code" : "734370000",
    "display" : "固定用内副子（プレート）（その他・特殊・スクリュー非使用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "176000.00"
    }]
  },
  {
    "code" : "736000000",
    "display" : "髄内釘（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "94900.00"
    }]
  },
  {
    "code" : "736010000",
    "display" : "髄内釘（大腿骨頸部型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "160000.00"
    }]
  },
  {
    "code" : "736020000",
    "display" : "髄内釘（集束型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6710.00"
    }]
  },
  {
    "code" : "736030000",
    "display" : "髄内釘（可変延長型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "301000.00"
    }]
  },
  {
    "code" : "736040000",
    "display" : "髄内釘（横止めスクリュー・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14600.00"
    }]
  },
  {
    "code" : "736050000",
    "display" : "髄内釘（横止めスクリュー・大腿骨頸部型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "34200.00"
    }]
  },
  {
    "code" : "736060000",
    "display" : "髄内釘（ナット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19800.00"
    }]
  },
  {
    "code" : "736070000",
    "display" : "固定釘（平面型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15600.00"
    }]
  },
  {
    "code" : "736080000",
    "display" : "固定釘（立体特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30700.00"
    }]
  },
  {
    "code" : "736100000",
    "display" : "固定用金属線（金属線・ワイヤー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16.00"
    }]
  },
  {
    "code" : "736110000",
    "display" : "固定用金属線（金属線・ケーブル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40700.00"
    }]
  },
  {
    "code" : "736120000",
    "display" : "固定用金属線（大転子専用締結器）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "120000.00"
    }]
  },
  {
    "code" : "736130000",
    "display" : "固定用金属ピン（創外固定器用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22200.00"
    }]
  },
  {
    "code" : "736140000",
    "display" : "固定用金属ピン（創外固定器用・抗緊張ピン・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "13600.00"
    }]
  },
  {
    "code" : "736150000",
    "display" : "固定用金属ピン（創外固定器用・抗緊張ピン・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25600.00"
    }]
  },
  {
    "code" : "736160000",
    "display" : "固定用金属ピン（一般用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "505.00"
    }]
  },
  {
    "code" : "736170000",
    "display" : "人工靱帯",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "56900.00"
    }]
  },
  {
    "code" : "736190000",
    "display" : "人工骨（汎用型・非吸収型・（顆粒・フィラー））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6390.00"
    }]
  },
  {
    "code" : "736200000",
    "display" : "人工骨（汎用型・非吸収型・多孔体）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12400.00"
    }]
  },
  {
    "code" : "736220000",
    "display" : "人工骨（汎用型・非吸収型・形状賦形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14100.00"
    }]
  },
  {
    "code" : "736230000",
    "display" : "人工骨（汎用型・吸収型・（顆粒・フィラー））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12200.00"
    }]
  },
  {
    "code" : "736240000",
    "display" : "人工骨（汎用型・吸収型・多孔体・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "36"
    },
    {
      "code" : "source-8",
      "valueString" : "ｍＬ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14000.00"
    }]
  },
  {
    "code" : "736250000",
    "display" : "人工骨（専用型・人工耳小骨）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11100.00"
    }]
  },
  {
    "code" : "736260000",
    "display" : "髄内釘（大腿骨頸部型・Ｘ線透過型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "156000.00"
    }]
  },
  {
    "code" : "736270000",
    "display" : "髄内釘（横止めスクリュー・大腿骨頸部型・Ｘ線透過型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "36700.00"
    }]
  },
  {
    "code" : "736280000",
    "display" : "人工骨（専用型・開頭穿孔術用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8590.00"
    }]
  },
  {
    "code" : "736290000",
    "display" : "人工骨（専用型・頭蓋骨・喉頭気管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "37500.00"
    }]
  },
  {
    "code" : "736310000",
    "display" : "人工骨（専用型・（椎弓・棘間用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29000.00"
    }]
  },
  {
    "code" : "736320000",
    "display" : "人工骨（専用型・椎体固定用・１椎体用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "148000.00"
    }]
  },
  {
    "code" : "736330000",
    "display" : "人工骨（専用型・椎体固定用・その他）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "303000.00"
    }]
  },
  {
    "code" : "736340000",
    "display" : "人工骨（専用型・骨盤用・腸骨稜用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "58500.00"
    }]
  },
  {
    "code" : "736350000",
    "display" : "人工骨（専用型・骨盤用・その他）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "159000.00"
    }]
  },
  {
    "code" : "736370000",
    "display" : "人工骨（専用型（肋骨・胸骨・四肢骨用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30300.00"
    }]
  },
  {
    "code" : "736400000",
    "display" : "骨セメント（頭蓋骨用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "621.00"
    }]
  },
  {
    "code" : "736410000",
    "display" : "骨セメント（人工関節固定用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "302.00"
    }]
  },
  {
    "code" : "736420000",
    "display" : "合成吸収性骨片接合材（スクリュー（一般用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "59900.00"
    }]
  },
  {
    "code" : "736430000",
    "display" : "合成吸収性骨片接合材（スクリュー（頭蓋・顎・顔面・小骨用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "33000.00"
    }]
  },
  {
    "code" : "736440000",
    "display" : "合成吸収性骨片接合材（ストレートプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38200.00"
    }]
  },
  {
    "code" : "736450000",
    "display" : "合成吸収性骨片接合材（その他のプレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54200.00"
    }]
  },
  {
    "code" : "736460000",
    "display" : "合成吸収性骨片接合材（骨・軟部組織固定用アンカー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42300.00"
    }]
  },
  {
    "code" : "736490000",
    "display" : "合成吸収性骨片接合材（ワッシャー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "16500.00"
    }]
  },
  {
    "code" : "736500000",
    "display" : "合成吸収性骨片接合材（ピン（一般用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "39500.00"
    }]
  },
  {
    "code" : "736510000",
    "display" : "合成吸収性骨片接合材（ピン（胸骨・肋骨用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31200.00"
    }]
  },
  {
    "code" : "736520000",
    "display" : "脳動脈瘤手術クリップ（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17500.00"
    }]
  },
  {
    "code" : "736530000",
    "display" : "脳動脈瘤手術クリップ（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20200.00"
    }]
  },
  {
    "code" : "736540000",
    "display" : "脳血流遮断用クリップ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7450.00"
    }]
  },
  {
    "code" : "736580000",
    "display" : "人工喉頭（音声回復用人工補装具・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9810.00"
    }]
  },
  {
    "code" : "736590000",
    "display" : "人工喉頭（呼気弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "51100.00"
    }]
  },
  {
    "code" : "736610000",
    "display" : "胃・食道静脈瘤圧迫止血用チューブ（食道止血用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29300.00"
    }]
  },
  {
    "code" : "736620000",
    "display" : "胃・食道静脈瘤圧迫止血用チューブ（胃止血用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "29200.00"
    }]
  },
  {
    "code" : "736630000",
    "display" : "胃・食道静脈瘤圧迫止血用チューブ（胃・食道止血用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "56400.00"
    }]
  },
  {
    "code" : "736640000",
    "display" : "組織代用人工繊維布（心血管系用（血管用フェルト・ファブリック））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "133.00"
    }]
  },
  {
    "code" : "736670000",
    "display" : "組織代用人工繊維布（ヘルニア修復・胸壁補強用（一般））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "79.00"
    }]
  },
  {
    "code" : "736680000",
    "display" : "組織代用人工繊維布（ヘルニア修復・胸壁補強用（形状付加型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19500.00"
    }]
  },
  {
    "code" : "736690000",
    "display" : "組織代用人工繊維布（ヘルニア修復・胸壁補強用（腹膜欠損用））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "413.00"
    }]
  },
  {
    "code" : "736700000",
    "display" : "組織代用人工繊維布（臓器欠損補強用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "165.00"
    }]
  },
  {
    "code" : "736710000",
    "display" : "組織代用人工繊維布（自動縫合器対応用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "8"
    },
    {
      "code" : "source-8",
      "valueString" : "組"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17600.00"
    }]
  },
  {
    "code" : "736720000",
    "display" : "組織代用人工繊維布（プレジェット・チューブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "162.00"
    }]
  },
  {
    "code" : "736730000",
    "display" : "皮膚欠損用創傷被覆材（真皮に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6.00"
    }]
  },
  {
    "code" : "736740000",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  },
  {
    "code" : "736750000",
    "display" : "皮膚欠損用創傷被覆材（皮下組織に至る創傷用・異形型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35.00"
    }]
  },
  {
    "code" : "736760000",
    "display" : "皮膚欠損用創傷被覆材（筋・骨に至る創傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25.00"
    }]
  },
  {
    "code" : "736770000",
    "display" : "非固着性シリコンガーゼ（広範囲熱傷用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1080.00"
    }]
  },
  {
    "code" : "736780000",
    "display" : "非固着性シリコンガーゼ（平坦部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142.00"
    }]
  },
  {
    "code" : "736790000",
    "display" : "非固着性シリコンガーゼ（凹凸部位用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "309.00"
    }]
  },
  {
    "code" : "736800000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・近位カテーテル・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22400.00"
    }]
  },
  {
    "code" : "736810000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・近位カテーテル・内視鏡型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "43600.00"
    }]
  },
  {
    "code" : "736820000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・リザーバー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "20800.00"
    }]
  },
  {
    "code" : "736830000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・バルブ・圧固定式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46600.00"
    }]
  },
  {
    "code" : "736840000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・バルブ・流量調節・圧可変式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "178000.00"
    }]
  },
  {
    "code" : "736850000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・遠位カテーテル・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "30800.00"
    }]
  },
  {
    "code" : "736860000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・遠位カテーテル・細径一体型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27000.00"
    }]
  },
  {
    "code" : "736870000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・コネクタ・ストレート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7630.00"
    }]
  },
  {
    "code" : "736880000",
    "display" : "頭・静脈、腹腔シャントバルブ（標準・コネクタ・スリーウェイ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12200.00"
    }]
  },
  {
    "code" : "736890000",
    "display" : "頭・静脈、腹腔シャントバルブ（特殊）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "64300.00"
    }]
  },
  {
    "code" : "736900000",
    "display" : "頭・静脈、腹腔シャントバルブ（ワンピース型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "53400.00"
    }]
  },
  {
    "code" : "736910000",
    "display" : "胸水・腹水シャントバルブ（シャントバルブ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "186000.00"
    }]
  },
  {
    "code" : "736920000",
    "display" : "胸水・腹水シャントバルブ（交換用部品・カテーテル・腹腔・胸腔用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24200.00"
    }]
  },
  {
    "code" : "736930000",
    "display" : "胸水・腹水シャントバルブ（交換用部品・カテーテル・静脈用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "25600.00"
    }]
  },
  {
    "code" : "736940000",
    "display" : "胸水・腹水シャントバルブ（交換用部品・コネクタ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4830.00"
    }]
  },
  {
    "code" : "736950000",
    "display" : "植込式心臓ペースメーカー用リード（経静脈・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "67500.00"
    }]
  },
  {
    "code" : "736960000",
    "display" : "植込式心臓ペースメーカー用リード（経静脈・シングルパスＶＤＤ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "106000.00"
    }]
  },
  {
    "code" : "736970000",
    "display" : "植込式心臓ペースメーカー用リード（リード・心筋用リード・単極）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "81700.00"
    }]
  },
  {
    "code" : "736980000",
    "display" : "植込式心臓ペースメーカー用リード（リード・心筋用リード・双極）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "90600.00"
    }]
  },
  {
    "code" : "736990000",
    "display" : "植込式心臓ペースメーカー用リード（アダプター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26400.00"
    }]
  },
  {
    "code" : "737000000",
    "display" : "植込式心臓ペースメーカー用リード（アクセサリー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3010.00"
    }]
  },
  {
    "code" : "737010000",
    "display" : "体外ペースメーカー用電極（一時ペーシング型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14400.00"
    }]
  },
  {
    "code" : "737020000",
    "display" : "体外ペースメーカー用電極（検査機能付加・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40500.00"
    }]
  },
  {
    "code" : "737030000",
    "display" : "体外ペースメーカー用電極（検査機能付加・冠状静脈洞型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "58700.00"
    }]
  },
  {
    "code" : "737040000",
    "display" : "体外ペースメーカー用電極（検査機能付加・房室弁輪部型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "137000.00"
    }]
  },
  {
    "code" : "737050000",
    "display" : "体外ペースメーカー用電極（検査機能付加（心房・心室内全域型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "403000.00"
    }]
  },
  {
    "code" : "737060000",
    "display" : "体表面ペーシング用電極",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4480.00"
    }]
  },
  {
    "code" : "737070000",
    "display" : "体外ペースメーカー用心臓植込ワイヤー（単極・固定機能あり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3910.00"
    }]
  },
  {
    "code" : "737080000",
    "display" : "体外ペースメーカー用心臓植込ワイヤー（単極・固定機能なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2510.00"
    }]
  },
  {
    "code" : "737090000",
    "display" : "体外ペースメーカー用心臓植込ワイヤー（双極以上）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "6500.00"
    }]
  },
  {
    "code" : "737100000",
    "display" : "遠心式体外循環用血液ポンプ（シール型・抗血栓性あり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "61700.00"
    }]
  },
  {
    "code" : "737110000",
    "display" : "遠心式体外循環用血液ポンプ（シール型・抗血栓性なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46500.00"
    }]
  },
  {
    "code" : "737120000",
    "display" : "遠心式体外循環用血液ポンプ（シールレス型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "45000.00"
    }]
  },
  {
    "code" : "737130000",
    "display" : "人工心肺回路（メイン回路・抗血栓性あり・成人用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "117000.00"
    }]
  },
  {
    "code" : "737130001",
    "display" : "人工心肺回路（メイン回路・抗血栓性あり・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "134000.00"
    }]
  },
  {
    "code" : "737140000",
    "display" : "人工心肺回路（メイン回路・抗血栓性なし・成人用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "106000.00"
    }]
  },
  {
    "code" : "737140001",
    "display" : "人工心肺回路（メイン回路・抗血栓性なし・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "124000.00"
    }]
  },
  {
    "code" : "737150000",
    "display" : "人工心肺回路（補助循環回路・抗血栓性あり・成人用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "69600.00"
    }]
  },
  {
    "code" : "737150001",
    "display" : "人工心肺回路（補助循環回路・抗血栓性あり・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "70900.00"
    }]
  },
  {
    "code" : "737160000",
    "display" : "人工心肺回路（補助循環回路・抗血栓性なし・成人用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40400.00"
    }]
  },
  {
    "code" : "737160001",
    "display" : "人工心肺回路（補助循環回路・抗血栓性なし・小児用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40400.00"
    }]
  },
  {
    "code" : "737170000",
    "display" : "人工心肺回路（心筋保護回路）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14000.00"
    }]
  },
  {
    "code" : "737180000",
    "display" : "人工心肺回路（血液濃縮回路）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "23600.00"
    }]
  },
  {
    "code" : "737190000",
    "display" : "人工心肺回路（分離体外循環回路）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "40600.00"
    }]
  },
  {
    "code" : "737200000",
    "display" : "人工心肺回路（個別機能品・貯血槽）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9030.00"
    }]
  },
  {
    "code" : "737210000",
    "display" : "人工心肺回路（個別機能品・カーディオトミーリザーバー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24900.00"
    }]
  },
  {
    "code" : "737220000",
    "display" : "人工心肺回路（個別機能品・ハードシェル静脈リザーバー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "26800.00"
    }]
  },
  {
    "code" : "737230000",
    "display" : "人工心肺回路（個別機能品・心筋保護用貯液槽）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8950.00"
    }]
  },
  {
    "code" : "737240000",
    "display" : "人工心肺回路（個別機能品・ラインフィルター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12800.00"
    }]
  },
  {
    "code" : "737250000",
    "display" : "人工心肺回路（個別機能品・回路洗浄用フィルター）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4100.00"
    }]
  },
  {
    "code" : "737260000",
    "display" : "人工心肺回路（個別機能品・血液学的パラメーター測定・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7110.00"
    }]
  },
  {
    "code" : "737270000",
    "display" : "人工心肺回路（個別機能品・熱交換器）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11400.00"
    }]
  },
  {
    "code" : "737280000",
    "display" : "人工心肺回路（個別機能品・安全弁）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4560.00"
    }]
  },
  {
    "code" : "737290000",
    "display" : "弁拡張用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "151000.00"
    }]
  },
  {
    "code" : "737300000",
    "display" : "心房中隔欠損作成術用カテーテル（バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "57900.00"
    }]
  },
  {
    "code" : "737310000",
    "display" : "心房中隔欠損作成術用カテーテル（ブレード型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "210000.00"
    }]
  },
  {
    "code" : "737320000",
    "display" : "ＰＴＡバルーンカテーテル（一般型・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31700.00"
    }]
  },
  {
    "code" : "737330000",
    "display" : "ＰＴＡバルーンカテーテル（一般型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "46100.00"
    }]
  },
  {
    "code" : "737360000",
    "display" : "ＰＴＡバルーンカテーテル（脳血管攣縮治療用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "52500.00"
    }]
  },
  {
    "code" : "737380000",
    "display" : "冠動脈灌流用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24500.00"
    }]
  },
  {
    "code" : "737410000",
    "display" : "オクリュージョンカテーテル（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15600.00"
    }]
  },
  {
    "code" : "737420000",
    "display" : "オクリュージョンカテーテル（特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "107000.00"
    }]
  },
  {
    "code" : "737440000",
    "display" : "血管内異物除去用カテーテル（細血管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "88700.00"
    }]
  },
  {
    "code" : "737450000",
    "display" : "血管内異物除去用カテーテル（大血管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "42800.00"
    }]
  },
  {
    "code" : "737460000",
    "display" : "血栓除去用カテーテル（バルーン付き・一般型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11600.00"
    }]
  },
  {
    "code" : "737470000",
    "display" : "血栓除去用カテーテル（バルーン付き・極細型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15400.00"
    }]
  },
  {
    "code" : "737480000",
    "display" : "血栓除去用カテーテル（バルーン付き・ダブルルーメン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17400.00"
    }]
  },
  {
    "code" : "737490000",
    "display" : "血栓除去用カテーテル（残存血栓除去用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35400.00"
    }]
  },
  {
    "code" : "737500000",
    "display" : "血栓除去用カテーテル（経皮的血栓除去用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31000.00"
    }]
  },
  {
    "code" : "737530000",
    "display" : "塞栓用コイル（コイル・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "10200.00"
    }]
  },
  {
    "code" : "737540000",
    "display" : "塞栓用コイル（コイル・機械式デタッチャブル型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54800.00"
    }]
  },
  {
    "code" : "737550000",
    "display" : "塞栓用コイル（コイル・電気式デタッチャブル型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "115000.00"
    }]
  },
  {
    "code" : "737560000",
    "display" : "塞栓用コイル（プッシャー）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "15600.00"
    }]
  },
  {
    "code" : "737570000",
    "display" : "汎用型圧測定用プローブ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "100000.00"
    }]
  },
  {
    "code" : "737580000",
    "display" : "循環機能評価用動脈カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "27800.00"
    }]
  },
  {
    "code" : "737590000",
    "display" : "静脈弁カッター（切開径固定型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24800.00"
    }]
  },
  {
    "code" : "737600000",
    "display" : "静脈弁カッター（切開径変動型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "86700.00"
    }]
  },
  {
    "code" : "737610000",
    "display" : "人工血管（永久留置型・大血管用・分岐なし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "110000.00"
    }]
  },
  {
    "code" : "737620000",
    "display" : "人工血管（永久留置型・大血管用・１分岐・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "174000.00"
    }]
  },
  {
    "code" : "737630000",
    "display" : "人工血管（永久留置型・大血管用・２分岐以上・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "237000.00"
    }]
  },
  {
    "code" : "737640000",
    "display" : "人工血管（永久留置型・大血管用・腹大動脈分岐用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "131000.00"
    }]
  },
  {
    "code" : "737650000",
    "display" : "人工血管（永久留置型・小血管用・標準型・外部サポートあり）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2560.00"
    }]
  },
  {
    "code" : "737660000",
    "display" : "人工血管（永久留置型・小血管用・標準型・外部サポートなし）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1870.00"
    }]
  },
  {
    "code" : "737670000",
    "display" : "人工血管（永久留置型・小血管・セルフシーリング・ヘパリン非使用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3960.00"
    }]
  },
  {
    "code" : "737680000",
    "display" : "人工血管（一時留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "54500.00"
    }]
  },
  {
    "code" : "737720000",
    "display" : "胆道結石除去用カテーテル（経皮的バルーン）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14100.00"
    }]
  },
  {
    "code" : "737730000",
    "display" : "胆道結石除去用カテーテル（内視鏡バルーン（ダブルルーメン））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31300.00"
    }]
  },
  {
    "code" : "737740000",
    "display" : "胆道結石除去用カテーテル（内視鏡バルーン（トリプルルーメン））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35300.00"
    }]
  },
  {
    "code" : "737750000",
    "display" : "胆道結石除去用カテーテル（内視鏡バルーン（十二指腸乳頭拡張付））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "63900.00"
    }]
  },
  {
    "code" : "737760000",
    "display" : "胆道結石除去用カテーテル（内視鏡バルーン（十二指腸乳頭切開付））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "59400.00"
    }]
  },
  {
    "code" : "737770000",
    "display" : "胆道結石除去用カテーテル（採石用バスケット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "38100.00"
    }]
  },
  {
    "code" : "737780000",
    "display" : "胆道結石除去用カテーテル（砕石用（全ディスポーザブル型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "41000.00"
    }]
  },
  {
    "code" : "737790000",
    "display" : "胆道結石除去用カテーテル（砕石用（一部ディスポーザブル型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14900.00"
    }]
  },
  {
    "code" : "737800000",
    "display" : "腎・尿管結石除去用カテーテルセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "31000.00"
    }]
  },
  {
    "code" : "737810000",
    "display" : "インスリン製剤等注射用ディスポーザブル注射器（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17.00"
    }]
  },
  {
    "code" : "737890000",
    "display" : "腹膜透析液交換セット（交換キット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "554.00"
    }]
  },
  {
    "code" : "737900000",
    "display" : "腹膜透析液交換セット（回路・Ｙセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "884.00"
    }]
  },
  {
    "code" : "737910000",
    "display" : "腹膜透析液交換セット（回路・ＡＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470.00"
    }]
  },
  {
    "code" : "737920000",
    "display" : "腹膜透析液交換セット（回路・ＩＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1040.00"
    }]
  },
  {
    "code" : "737960000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "183.00"
    }]
  },
  {
    "code" : "737980000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・経腸栄養用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1600.00"
    }]
  },
  {
    "code" : "737990000",
    "display" : "栄養用ディスポカテ（在宅）（経鼻用・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2110.00"
    }]
  },
  {
    "code" : "738000000",
    "display" : "栄養用ディスポカテ（在宅）（腸瘻用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3870.00"
    }]
  },
  {
    "code" : "738100000",
    "display" : "腹膜透析液交換セット（回路・Ｙセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "884.00"
    }]
  },
  {
    "code" : "738110000",
    "display" : "腹膜透析液交換セット（回路・ＡＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5470.00"
    }]
  },
  {
    "code" : "738120000",
    "display" : "腹膜透析液交換セット（回路・ＩＰＤセット）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1040.00"
    }]
  },
  {
    "code" : "738140000",
    "display" : "腹水濾過器、濃縮再静注用濃縮器（回路を含む）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "60600.00"
    }]
  },
  {
    "code" : "738150000",
    "display" : "血管造影用シースイントロデューサーセット（一般用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2130.00"
    }]
  },
  {
    "code" : "738160000",
    "display" : "血管造影用シースイントロデューサーセット（蛇行血管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2680.00"
    }]
  },
  {
    "code" : "738170000",
    "display" : "血管造影用シースイントロデューサーセット（一般用・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2130.00"
    }]
  },
  {
    "code" : "738180000",
    "display" : "血管造影用カテーテル（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1660.00"
    }]
  },
  {
    "code" : "738200000",
    "display" : "血管造影用ガイドワイヤー（交換用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2090.00"
    }]
  },
  {
    "code" : "738210000",
    "display" : "血管造影用ガイドワイヤー（微細血管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12500.00"
    }]
  },
  {
    "code" : "738220000",
    "display" : "ＰＴＣＡ用カテーテル用ガイドワイヤー（一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9990.00"
    }]
  },
  {
    "code" : "738230000",
    "display" : "ＰＴＣＡ用カテーテル用ガイドワイヤー（複合・高度狭窄部位）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14600.00"
    }]
  },
  {
    "code" : "738240000",
    "display" : "携帯型ディスポーザブル注入ポンプ（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3080.00"
    }]
  },
  {
    "code" : "738260000",
    "display" : "腎瘻・膀胱瘻用材料（腎瘻用カテーテル・ストレート型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "740.00"
    }]
  },
  {
    "code" : "738290000",
    "display" : "腎瘻・膀胱瘻用材料（腎瘻用カテーテル・ステント型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7420.00"
    }]
  },
  {
    "code" : "738300000",
    "display" : "腎瘻・膀胱瘻用材料（腎瘻用カテーテル・腎盂バルーン型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2290.00"
    }]
  },
  {
    "code" : "738310000",
    "display" : "腎瘻・膀胱瘻用材料（膀胱瘻用カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3770.00"
    }]
  },
  {
    "code" : "738350000",
    "display" : "尿道ステント（一時留置（交換）型・長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "169000.00"
    }]
  },
  {
    "code" : "738360000",
    "display" : "尿道ステント（一時留置（交換）型・短期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "33600.00"
    }]
  },
  {
    "code" : "738370000",
    "display" : "人工股関節用材（骨盤側材・臼蓋形成用カップ（直）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "124000.00"
    }]
  },
  {
    "code" : "738380000",
    "display" : "人工股関節用材（骨盤側材・臼蓋形成用カップ（間）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "55300.00"
    }]
  },
  {
    "code" : "738390000",
    "display" : "人工股関節用材（骨盤側材・ライナー・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48000.00"
    }]
  },
  {
    "code" : "738400000",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステム（直）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "272000.00"
    }]
  },
  {
    "code" : "738410000",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステム（間）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "137000.00"
    }]
  },
  {
    "code" : "738420000",
    "display" : "人工股関節用材（大腿骨側材・大腿骨ステムヘッド（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "80800.00"
    }]
  },
  {
    "code" : "738430000",
    "display" : "人工股関節用材（大腿骨側材・骨頭用・モノポーラカップ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "87200.00"
    }]
  },
  {
    "code" : "738440000",
    "display" : "人工股関節用材（大腿骨側材・骨頭用・バイポーラカップ（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "96800.00"
    }]
  },
  {
    "code" : "738450000",
    "display" : "人工股関節用材（単純人工骨頭）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "101000.00"
    }]
  },
  {
    "code" : "738460000",
    "display" : "人工膝関節用材（大腿骨側材・全置換用（直））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "240000.00"
    }]
  },
  {
    "code" : "738470000",
    "display" : "人工膝関節用材（大腿骨側材・全置換用（間）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "236000.00"
    }]
  },
  {
    "code" : "738480000",
    "display" : "人工膝関節用材（大腿骨側材・片側置換用（直））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "177000.00"
    }]
  },
  {
    "code" : "738490000",
    "display" : "人工膝関節用材（大腿骨側材・片側置換用（間）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "142000.00"
    }]
  },
  {
    "code" : "738500000",
    "display" : "人工膝関節用材（脛骨側材・全置換用（直）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "147000.00"
    }]
  },
  {
    "code" : "738510000",
    "display" : "人工膝関節用材（脛骨側材・全置換用（間））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "140000.00"
    }]
  },
  {
    "code" : "738520000",
    "display" : "人工膝関節用材（脛骨側材・片側置換用（直））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "161000.00"
    }]
  },
  {
    "code" : "738530000",
    "display" : "人工膝関節用材（脛骨側材・片側置換用（間）・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "105000.00"
    }]
  },
  {
    "code" : "738540000",
    "display" : "人工膝関節用材（膝蓋骨材・膝蓋骨置換用（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "32000.00"
    }]
  },
  {
    "code" : "738560000",
    "display" : "人工膝関節用材（インサート（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48300.00"
    }]
  },
  {
    "code" : "738570000",
    "display" : "オプション部品（人工関節用部品・一般オプション部品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19800.00"
    }]
  },
  {
    "code" : "738580000",
    "display" : "オプション部品（人工膝関節用部品・人工関節用部品（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65500.00"
    }]
  },
  {
    "code" : "738590000",
    "display" : "オプション部品（人工関節固定強化部品（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11800.00"
    }]
  },
  {
    "code" : "738600000",
    "display" : "オプション部品（再建用強化部品）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "588000.00"
    }]
  },
  {
    "code" : "738610000",
    "display" : "人工肩関節用材（肩甲骨側材・グレノイドコンポーネント・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "117000.00"
    }]
  },
  {
    "code" : "738620000",
    "display" : "人工肩関節用材（上腕骨側材・上腕骨ステム・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "270000.00"
    }]
  },
  {
    "code" : "738630000",
    "display" : "人工肘関節用材（上腕骨ステム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "242000.00"
    }]
  },
  {
    "code" : "738640000",
    "display" : "人工肘関節用材（尺骨ステム）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "193000.00"
    }]
  },
  {
    "code" : "738650000",
    "display" : "人工肘関節用材（橈骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "156000.00"
    }]
  },
  {
    "code" : "738660000",
    "display" : "人工手関節・足関節用材（手関節用・橈骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "738670000",
    "display" : "人工手関節・足関節用材（手関節用・中手骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "738690000",
    "display" : "人工手関節・足関節用材（足関節用・脛骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "362000.00"
    }]
  },
  {
    "code" : "738700000",
    "display" : "人工手関節・足関節用材（足関節用・距骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "287000.00"
    }]
  },
  {
    "code" : "738710000",
    "display" : "人工指関節用材（手指関節用・手根中手関節用・大菱形骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "149000.00"
    }]
  },
  {
    "code" : "738720000",
    "display" : "人工指関節用材（手指関節用・手根中手関節用・中手骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "176000.00"
    }]
  },
  {
    "code" : "738730000",
    "display" : "人工指関節用材（手指関節用・その他手指関節用・近位側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "107000.00"
    }]
  },
  {
    "code" : "738740000",
    "display" : "人工指関節用材（手指関節用・その他手指関節用・遠位側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "91700.00"
    }]
  },
  {
    "code" : "738750000",
    "display" : "人工指関節用材（手指関節用・その他手指関節用・一体型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "95900.00"
    }]
  },
  {
    "code" : "738770000",
    "display" : "人工指関節用材（足指関節用・近位側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "738780000",
    "display" : "人工指関節用材（足指関節用・遠位側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "738790000",
    "display" : "人工指関節用材（足指関節用・一体型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "95500.00"
    }]
  },
  {
    "code" : "738800000",
    "display" : "上肢再建用人工関節用材（再建用上腕骨近位補綴用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "409000.00"
    }]
  },
  {
    "code" : "738810000",
    "display" : "上肢再建用人工関節用材（再建用上腕骨遠位補綴用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "600000.00"
    }]
  },
  {
    "code" : "738820000",
    "display" : "上肢再建用人工関節用材（再建用尺骨側材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233000.00"
    }]
  },
  {
    "code" : "738830000",
    "display" : "下肢再建用人工関節用材（再建用臼蓋形成カップ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "589000.00"
    }]
  },
  {
    "code" : "738840000",
    "display" : "下肢再建用人工関節用材（再建用大腿骨近位補綴用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "886000.00"
    }]
  },
  {
    "code" : "738850000",
    "display" : "下肢再建用人工関節用材（再建用大腿骨遠位補綴用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "756000.00"
    }]
  },
  {
    "code" : "738860000",
    "display" : "下肢再建用人工関節用材（再建用大腿骨表面置換用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "625000.00"
    }]
  },
  {
    "code" : "738870000",
    "display" : "下肢再建用人工関節用材（再建用脛骨近位補綴用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "733000.00"
    }]
  },
  {
    "code" : "738880000",
    "display" : "下肢再建用人工関節用材（再建用脛骨表面置換用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "698000.00"
    }]
  },
  {
    "code" : "738890000",
    "display" : "カスタムメイド人工関節",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "738900000",
    "display" : "固定用金属線（金属線・バンド）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "40"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "242.00"
    }]
  },
  {
    "code" : "738910000",
    "display" : "人工骨頭帽",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "243000.00"
    }]
  },
  {
    "code" : "738920000",
    "display" : "組織代用人工繊維布（心血管系用・心膜シート）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "394.00"
    }]
  },
  {
    "code" : "738930000",
    "display" : "組織代用人工繊維布（心血管系用・心血管修復パッチ・一般）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1070.00"
    }]
  },
  {
    "code" : "738960000",
    "display" : "ディスポーザブル人工肺（膜型肺・補助循環呼吸型・一般用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "141000.00"
    }]
  },
  {
    "code" : "738970000",
    "display" : "ガイディングカテーテル（冠動脈用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "8150.00"
    }]
  },
  {
    "code" : "738990000",
    "display" : "ガイディングカテーテル（脳血管用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "21800.00"
    }]
  },
  {
    "code" : "739000000",
    "display" : "ＰＴＡバルーンカテーテル（カッティング型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "128000.00"
    }]
  },
  {
    "code" : "739200000",
    "display" : "液体酸素・定置式液化酸素貯槽（ＣＥ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.19"
    }]
  },
  {
    "code" : "739210000",
    "display" : "液体酸素・可搬式液化酸素容器（ＬＧＣ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.32"
    }]
  },
  {
    "code" : "739220000",
    "display" : "酸素ボンベ・大型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.42"
    }]
  },
  {
    "code" : "739230000",
    "display" : "酸素ボンベ・小型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2.36"
    }]
  },
  {
    "code" : "739240000",
    "display" : "液体酸素・定置式液化酸素貯槽（ＣＥ）（離島等）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.29"
    }]
  },
  {
    "code" : "739250000",
    "display" : "液体酸素・可搬式液化酸素容器（ＬＧＣ）（離島等）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.47"
    }]
  },
  {
    "code" : "739260000",
    "display" : "酸素ボンベ・大型（離島等）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.63"
    }]
  },
  {
    "code" : "739270000",
    "display" : "酸素ボンベ・小型（離島等）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3.15"
    }]
  },
  {
    "code" : "739280000",
    "display" : "ペースメーカ用カテーテル電極用シースイントロデューサーセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2680.00"
    }]
  },
  {
    "code" : "739290000",
    "display" : "髄内釘（肋骨型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "55600.00"
    }]
  },
  {
    "code" : "739300000",
    "display" : "体外ペースメーカー用電極（検査機能付加・心房内・心室内全域型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "423000.00"
    }]
  },
  {
    "code" : "739310000",
    "display" : "特殊カテーテル（破砕型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "429000.00"
    }]
  },
  {
    "code" : "739310001",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（パルス・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "681000.00"
    }]
  },
  {
    "code" : "739310002",
    "display" : "培養ヒト角膜内皮細胞・調製・移植キット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "9464500.00"
    }]
  },
  {
    "code" : "739310003",
    "display" : "弁周囲欠損孔閉鎖セット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "675400.00"
    }]
  },
  {
    "code" : "739310004",
    "display" : "血栓除去用カテーテル（経皮的血栓除去用・分離捕捉型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1050000.00"
    }]
  },
  {
    "code" : "739310005",
    "display" : "大動脈分岐部用フィルターセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "520000.00"
    }]
  },
  {
    "code" : "739310006",
    "display" : "静脈用ステントセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "335000.00"
    }]
  },
  {
    "code" : "739310007",
    "display" : "脊椎ロッド（標準型・患者適合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "80100.00"
    }]
  },
  {
    "code" : "739310008",
    "display" : "脊椎ロッド（特殊型・患者適合型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "80100.00"
    }]
  },
  {
    "code" : "739310009",
    "display" : "植込式心臓ペースメーカー用リード（経静脈・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "77000.00"
    }]
  },
  {
    "code" : "739310010",
    "display" : "植込型除細動器（３型・胸骨下植込式電極併用型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3560000.00"
    }]
  },
  {
    "code" : "739310011",
    "display" : "植込型除細動器用カテーテル電極（胸骨下植込式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "650000.00"
    }]
  },
  {
    "code" : "739310012",
    "display" : "ガイディングカテーテル（脳血管用・自己拡張型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "284000.00"
    }]
  },
  {
    "code" : "739310013",
    "display" : "血管内血栓異物除去用留置カテ（頸動脈ステント・経頸動脈型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "560000.00"
    }]
  },
  {
    "code" : "739310014",
    "display" : "心房中隔穿刺針（高周波型・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "60900.00"
    }]
  },
  {
    "code" : "739310015",
    "display" : "仙骨神経刺激装置（長期留置型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1060000.00"
    }]
  },
  {
    "code" : "739310016",
    "display" : "血管内超音波プローブ（近赤外線分光法機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "132000.00"
    }]
  },
  {
    "code" : "739310017",
    "display" : "消化器用瘻孔形成ドレナージステント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "502000.00"
    }]
  },
  {
    "code" : "739310019",
    "display" : "骨セメント（脊椎椎体形成用（椎体形成用材料セット一体型））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "19800.00"
    }]
  },
  {
    "code" : "739310020",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・メイン・分枝血管連結型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3320000.00"
    }]
  },
  {
    "code" : "739310021",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・補助・分枝血管連結型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1020000.00"
    }]
  },
  {
    "code" : "739310022",
    "display" : "大動脈用ステントグラフト（胸部大動脈用・分枝血管部分）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "976000.00"
    }]
  },
  {
    "code" : "739310024",
    "display" : "薬剤溶出型吸収性副鼻腔用ステント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "124000.00"
    }]
  },
  {
    "code" : "739310025",
    "display" : "アルコール依存症飲酒量低減治療補助アプリ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "7010.00"
    }]
  },
  {
    "code" : "739310026",
    "display" : "上腕静脈用カテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "5790.00"
    }]
  },
  {
    "code" : "739310027",
    "display" : "ガイディングカテーテル（分枝血管用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "102000.00"
    }]
  },
  {
    "code" : "739310028",
    "display" : "末梢血管用ステントセット（生体吸収・再狭窄抑制型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "259000.00"
    }]
  },
  {
    "code" : "739310029",
    "display" : "末梢血管用ステントセット（生体吸収・再狭窄抑制型）・指定番号",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "264000.00"
    }]
  },
  {
    "code" : "739310030",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・メイン・分枝血管連結型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3820000.00"
    }]
  },
  {
    "code" : "739310031",
    "display" : "大動脈用ステントグラフト（腹部大動脈用・メイン・分枝血管）・指定",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3840000.00"
    }]
  },
  {
    "code" : "739310032",
    "display" : "末梢血管用ステントグラフト（腹部大動脈分枝血管対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "322000.00"
    }]
  },
  {
    "code" : "739310033",
    "display" : "軟骨修復材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1170000.00"
    }]
  },
  {
    "code" : "750080000",
    "display" : "膀胱留置用ディスポーザブルカテーテル（在宅）（２管一般（１））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "233.00"
    }]
  },
  {
    "code" : "750110001",
    "display" : "体表面用電場電極（膠芽腫用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "35900.00"
    }]
  },
  {
    "code" : "750110002",
    "display" : "体表面用電場電極（非小細胞肺癌用・小型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48800.00"
    }]
  },
  {
    "code" : "750110003",
    "display" : "体表面用電場電極（非小細胞肺癌用・大型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65000.00"
    }]
  },
  {
    "code" : "750110004",
    "display" : "経皮的カテーテル心筋焼灼術用カテーテル（パルス・熱・検査機能）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "883000.00"
    }]
  },
  {
    "code" : "750110005",
    "display" : "ＰＴＡバルーンカテーテル（再狭窄抑制型・橈骨動脈穿刺対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "192000.00"
    }]
  },
  {
    "code" : "750110006",
    "display" : "心腔内超音波プローブ（再製造・磁気センサー付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "229000.00"
    }]
  },
  {
    "code" : "750110007",
    "display" : "体表面用電場電極（非小細胞肺癌用・小型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48800.00"
    }]
  },
  {
    "code" : "750110008",
    "display" : "体表面用電場電極（非小細胞肺癌用・大型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "65000.00"
    }]
  },
  {
    "code" : "750110009",
    "display" : "植込型骨導補聴器（直接振動型）（インプラント・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "744000.00"
    }]
  },
  {
    "code" : "750110010",
    "display" : "植込型骨導補聴器（直接振動型）（音声信号処理装置・特殊型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "325000.00"
    }]
  },
  {
    "code" : "750110011",
    "display" : "冷凍アブレーション用バルーンカテーテル",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "389000.00"
    }]
  },
  {
    "code" : "750110012",
    "display" : "腎神経焼灼術用カテーテル（超音波エネルギー式・カテーテル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "694000.00"
    }]
  },
  {
    "code" : "750110013",
    "display" : "腎神経焼灼術用カテーテル（超音波エネルギー式・カートリッジ）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "124000.00"
    }]
  },
  {
    "code" : "750110014",
    "display" : "腎神経焼灼術用カテーテル（高周波エネルギー式）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1410000.00"
    }]
  },
  {
    "code" : "750110015",
    "display" : "経皮的三尖弁クリップシステム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3060000.00"
    }]
  },
  {
    "code" : "750110016",
    "display" : "経皮的三尖弁クリップシステム（加算）（２個以上使用する場合）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1530000.00"
    }]
  },
  {
    "code" : "750110017",
    "display" : "血管造影用シースイントロデューサーセット（心腔内リード等・標準）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2680.00"
    }]
  },
  {
    "code" : "750110018",
    "display" : "血管造影用シースイントロデューサーセット（心腔内リード等・特殊）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22600.00"
    }]
  },
  {
    "code" : "750110019",
    "display" : "人工股関節用材（骨盤側材・臼蓋形成用カップ（間）・デュアル）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "176000.00"
    }]
  },
  {
    "code" : "750110020",
    "display" : "固定用内副子（プレート）（その他・標準・下顎骨等再建）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62300.00"
    }]
  },
  {
    "code" : "750110021",
    "display" : "固定用内副子（プレート）（その他・標準・骨盤再建）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62300.00"
    }]
  },
  {
    "code" : "750110022",
    "display" : "固定用内副子（プレート）（その他・標準・肋骨再建）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "62300.00"
    }]
  },
  {
    "code" : "750110023",
    "display" : "骨セメント（大腿骨頸部用）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1860.00"
    }]
  },
  {
    "code" : "750110024",
    "display" : "脳・脊髄・仙骨神経刺激装置用リード（セット・４又８極・脳・脊髄）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "155000.00"
    }]
  },
  {
    "code" : "750110025",
    "display" : "脳・脊髄・仙骨神経刺激装置用リード（セット・４又８極・仙骨）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "297000.00"
    }]
  },
  {
    "code" : "750110026",
    "display" : "ガイディングカテーテル（その他血管用・標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17200.00"
    }]
  },
  {
    "code" : "750110027",
    "display" : "ガイディングカテーテル（その他血管用・橈骨動脈穿刺対応型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "22000.00"
    }]
  },
  {
    "code" : "750110028",
    "display" : "補助循環用ポンプカテーテル（高流量型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "3450000.00"
    }]
  },
  {
    "code" : "750110029",
    "display" : "消化器内視鏡用止血材（鉱物由来非吸収性局所止血材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2640.00"
    }]
  },
  {
    "code" : "750110030",
    "display" : "消化器内視鏡用止血材（アミノ酸由来非吸収性局所止血材）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "17600.00"
    }]
  },
  {
    "code" : "750110031",
    "display" : "人工内耳用インプラント（電極及び受信－刺激器）・長時間稼働型",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1690000.00"
    }]
  },
  {
    "code" : "750110032",
    "display" : "肝内門脈大循環シャント用ステントグラフト",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "792000.00"
    }]
  },
  {
    "code" : "750110033",
    "display" : "肝内門脈大循環シャント用アクセスセット",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "102000.00"
    }]
  },
  {
    "code" : "750110034",
    "display" : "小児注意欠如多動症治療補助アプリ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "14500.00"
    }]
  },
  {
    "code" : "750110035",
    "display" : "不眠障害治療支援アプリ",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "24100.00"
    }]
  },
  {
    "code" : "750110036",
    "display" : "シルクエラスチン使用創傷被覆材",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "1460.00"
    }]
  },
  {
    "code" : "750110037",
    "display" : "ＣＡＤ／ＣＡＭブリッジ用材料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "10"
    },
    {
      "code" : "source-8",
      "valueString" : "個"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "11700.00"
    }]
  },
  {
    "code" : "750110038",
    "display" : "デンプン由来吸収性局所止血材（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12600.00"
    }]
  },
  {
    "code" : "750110039",
    "display" : "デンプン由来吸収性局所止血材（織布型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "750110040",
    "display" : "胆道ステントセット（自動・永久（分岐部対応型）・カバー有）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "345000.00"
    }]
  },
  {
    "code" : "750110041",
    "display" : "胆道ステントセット（自動・永久（分岐部対応型）・カバー無）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "340000.00"
    }]
  },
  {
    "code" : "750110042",
    "display" : "微線維性コラーゲン（フロアブル型（トロンビン非含有））",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48700.00"
    }]
  },
  {
    "code" : "750110043",
    "display" : "植込型除細動器（３型・内因性抗頻拍ペーシング機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2720000.00"
    }]
  },
  {
    "code" : "750110044",
    "display" : "植込型除細動器（５型・内因性抗頻拍ペーシング機能付き）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "2800000.00"
    }]
  },
  {
    "code" : "750110045",
    "display" : "両室ペーシング機能付き植込型除細動器（単又は双極・内因性抗頻拍）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4550000.00"
    }]
  },
  {
    "code" : "750110046",
    "display" : "両室ペーシング機能付き植込型除細動器（４極用・内因性抗頻拍）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4960000.00"
    }]
  },
  {
    "code" : "750110047",
    "display" : "血管内光断層撮影用カテーテル（血管内超音波プローブ一体型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "132000.00"
    }]
  },
  {
    "code" : "750110048",
    "display" : "経カテーテル人工生体弁セット（バルーン拡張・特殊型）・指定番号",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "4940000.00"
    }]
  },
  {
    "code" : "750110049",
    "display" : "吸収性食道用ステント",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "261000.00"
    }]
  },
  {
    "code" : "750110050",
    "display" : "ヒトｉＰＳ細胞由来心筋細胞シート",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "53200000.00"
    }]
  },
  {
    "code" : "750110051",
    "display" : "除細動機能付き体外式ペースメーカ用心臓植込ワイヤー",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "79600.00"
    }]
  },
  {
    "code" : "750110052",
    "display" : "デンプン由来吸収性局所止血材（標準型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "33"
    },
    {
      "code" : "source-8",
      "valueString" : "ｇ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "12600.00"
    }]
  },
  {
    "code" : "750110053",
    "display" : "デンプン由来吸収性局所止血材（織布型）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "41"
    },
    {
      "code" : "source-8",
      "valueString" : "ｃｍ２"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "48.00"
    }]
  },
  {
    "code" : "770020070",
    "display" : "酸素補正率１．３（１気圧）",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "5"
    },
    {
      "code" : "source-10",
      "valueString" : "30.00"
    }]
  },
  {
    "code" : "770030070",
    "display" : "高気圧酸素加算",
    "property" : [{
      "code" : "source-7",
      "valueString" : "54"
    },
    {
      "code" : "source-8",
      "valueString" : "気圧"
    },
    {
      "code" : "source-9",
      "valueString" : "9"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770040000",
    "display" : "窒素",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "1"
    },
    {
      "code" : "source-10",
      "valueString" : "0.12"
    }]
  },
  {
    "code" : "770050000",
    "display" : "高線量率イリジウム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770060000",
    "display" : "低線量率イリジウム",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770070000",
    "display" : "放射性粒子",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770080000",
    "display" : "コバルト",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770090000",
    "display" : "検査等で使用したガスの費用",
    "property" : [{
      "code" : "source-7",
      "valueString" : "37"
    },
    {
      "code" : "source-8",
      "valueString" : "Ｌ"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770100000",
    "display" : "現像料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "2"
    },
    {
      "code" : "source-8",
      "valueString" : "回"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "770110000",
    "display" : "送料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "2"
    },
    {
      "code" : "source-8",
      "valueString" : "回"
    },
    {
      "code" : "source-9",
      "valueString" : "2"
    },
    {
      "code" : "source-10",
      "valueString" : "0.00"
    }]
  },
  {
    "code" : "799990070",
    "display" : "フィルム料（乳幼児）加算",
    "property" : [{
      "code" : "source-7",
      "valueString" : "0"
    },
    {
      "code" : "source-9",
      "valueString" : "5"
    },
    {
      "code" : "source-10",
      "valueString" : "10.00"
    }]
  }]
}

```
