# 70 検体検査結果値タイプ：HL7表0125 値型（SS-MIX2収載） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **70 検体検査結果値タイプ：HL7表0125 値型（SS-MIX2収載）**

## CodeSystem: 70 検体検査結果値タイプ：HL7表0125 値型（SS-MIX2収載） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-lab-result-value-type-hl70125 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHLabResultValueTypeHl70125CS |

 
説明自由文：OBX-2用。HL7の全データ型一覧とは異なる。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：SS-MIX2 Ver.1.2i 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www.jami.jp/wp-content/uploads/2024/05/SS-MIX2-標準化ストレージ-仕様書-Ver.1.2i_コード表.pdf 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：OBX-2用。HL7の全データ型一覧とは異なる。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-lab-result-value-type-hl70125",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-lab-result-value-type-hl70125",
  "name" : "CosmosHLabResultValueTypeHl70125CS",
  "title" : "70 検体検査結果値タイプ：HL7表0125 値型（SS-MIX2収載）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：OBX-2用。HL7の全データ型一覧とは異なる。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：SS-MIX2 Ver.1.2i\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.jami.jp/wp-content/uploads/2024/05/SS-MIX2-標準化ストレージ-仕様書-Ver.1.2i_コード表.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：OBX-2用。HL7の全データ型一覧とは異なる。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 25,
  "concept" : [{
    "code" : "AD",
    "display" : "住所"
  },
  {
    "code" : "CWE",
    "display" : "例外を含むコード化値"
  },
  {
    "code" : "CF",
    "display" : "書式付コード化値"
  },
  {
    "code" : "CK",
    "display" : "点検数字付き複合 ID"
  },
  {
    "code" : "CN",
    "display" : "複合 ID と名前"
  },
  {
    "code" : "CP",
    "display" : "合成価格"
  },
  {
    "code" : "CX",
    "display" : "検査数字を備えた拡張合成 ID"
  },
  {
    "code" : "DT",
    "display" : "日付"
  },
  {
    "code" : "ED",
    "display" : "カプセルに入れられたデータ"
  },
  {
    "code" : "FT",
    "display" : "書式付テキスト（表示）"
  },
  {
    "code" : "MO",
    "display" : "貨幣"
  },
  {
    "code" : "NM",
    "display" : "数値"
  },
  {
    "code" : "PN",
    "display" : "人名"
  },
  {
    "code" : "RP",
    "display" : "参照ポインタ"
  },
  {
    "code" : "SN",
    "display" : "構造化した数値"
  },
  {
    "code" : "ST",
    "display" : "文字列データ"
  },
  {
    "code" : "TM",
    "display" : "時間"
  },
  {
    "code" : "TN",
    "display" : "電話番号"
  },
  {
    "code" : "TS",
    "display" : "時間スタンプ（日時）"
  },
  {
    "code" : "TX",
    "display" : "テキストデータ（表示）"
  },
  {
    "code" : "XAD",
    "display" : "拡張アドレス"
  },
  {
    "code" : "XCN",
    "display" : "人の拡張合成名前および番号"
  },
  {
    "code" : "XON",
    "display" : "組織の拡張合成名前および番号"
  },
  {
    "code" : "XPN",
    "display" : "拡張人番号（人名）"
  },
  {
    "code" : "XTN",
    "display" : "地域遠隔通信番号"
  }]
}

```
