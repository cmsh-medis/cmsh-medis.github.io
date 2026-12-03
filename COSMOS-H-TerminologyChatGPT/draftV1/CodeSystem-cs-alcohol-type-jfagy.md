# 09 飲酒の種類：飲酒の種類の基礎コード（JFAGY酒類分類） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **09 飲酒の種類：飲酒の種類の基礎コード（JFAGY酒類分類）**

## CodeSystem: 09 飲酒の種類：飲酒の種類の基礎コード（JFAGY酒類分類） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-alcohol-type-jfagy | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAlcoholTypeJfagyCS |

 
説明自由文：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。 
コード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_JfagyFoodAllergen_CS 
出典の版・時点：2026.9.25 
収載範囲：JFAGY食品分類の酒類配下からビール酵母を除く19コードを収載。食品全体のコード表は収載しない。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：Copyright 東京大学大学院医学系研究科医療情報学分野, 一般社団法人日本医療情報学会 
備考情報：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。 

 This Code system is referenced in the content logical definition of the following value sets: 

* [09 飲酒の種類（抽出案）](ValueSet-vs-alcohol-type-jfagy-1.md)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-alcohol-type-jfagy",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-alcohol-type-jfagy",
  "name" : "CosmosHAlcoholTypeJfagyCS",
  "title" : "09 飲酒の種類：飲酒の種類の基礎コード（JFAGY酒類分類）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_JfagyFoodAllergen_CS\n\n出典の版・時点：2026.9.25\n\n収載範囲：JFAGY食品分類の酒類配下からビール酵母を除く19コードを収載。食品全体のコード表は収載しない。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright 東京大学大学院医学系研究科医療情報学分野, 一般社団法人日本医療情報学会\n\n備考情報：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "hierarchyMeaning" : "grouped-by",
  "content" : "complete",
  "count" : 19,
  "property" : [{
    "code" : "source-7",
    "description" : "子概念あり",
    "type" : "string"
  },
  {
    "code" : "source-8",
    "description" : "元の階層番号",
    "type" : "string"
  }],
  "concept" : [{
    "code" : "J9FH13000000",
    "display" : "アルコール飲料",
    "property" : [{
      "code" : "source-7",
      "valueString" : "true"
    },
    {
      "code" : "source-8",
      "valueString" : "1.9.3"
    }],
    "concept" : [{
      "code" : "J9FH13110000",
      "display" : "ビール",
      "property" : [{
        "code" : "source-7",
        "valueString" : "true"
      },
      {
        "code" : "source-8",
        "valueString" : "1.9.3.1"
      }]
    },
    {
      "code" : "J9FH13120000",
      "display" : "果実酒",
      "property" : [{
        "code" : "source-7",
        "valueString" : "true"
      },
      {
        "code" : "source-8",
        "valueString" : "1.9.3.2"
      }],
      "concept" : [{
        "code" : "J9FH13121100",
        "display" : "ぶどう酒",
        "property" : [{
          "code" : "source-8",
          "valueString" : "1.9.3.2.1"
        }]
      }]
    },
    {
      "code" : "J9FH13130000",
      "display" : "清酒",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.3"
      }]
    },
    {
      "code" : "J9FH13140000",
      "display" : "濁酒",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.4"
      }]
    },
    {
      "code" : "J9FH13150000",
      "display" : "焼酎",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.5"
      }]
    },
    {
      "code" : "J9FH13160000",
      "display" : "ウイスキー",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.6"
      }]
    },
    {
      "code" : "J9FH13170000",
      "display" : "ブランデー",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.7"
      }]
    },
    {
      "code" : "J9FH13180000",
      "display" : "ジン",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.8"
      }]
    },
    {
      "code" : "J9FH13190000",
      "display" : "ラム",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.9"
      }]
    },
    {
      "code" : "J9FH13210000",
      "display" : "ウオッカ",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.10"
      }]
    },
    {
      "code" : "J9FH13220000",
      "display" : "エチルアルコール",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.11"
      }]
    },
    {
      "code" : "J9FH13230000",
      "display" : "みりん",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.12"
      }]
    },
    {
      "code" : "J9FH13240000",
      "display" : "合成清酒",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.13"
      }]
    },
    {
      "code" : "J9FH13250000",
      "display" : "白酒",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.14"
      }]
    },
    {
      "code" : "J9FH13260000",
      "display" : "リキュール",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.15"
      }]
    },
    {
      "code" : "J9FH13980000",
      "display" : "アルコール飲料（その他）",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.16"
      }]
    },
    {
      "code" : "J9FH13990000",
      "display" : "アルコール飲料（詳細不明）",
      "property" : [{
        "code" : "source-8",
        "valueString" : "1.9.3.17"
      }]
    }]
  }]
}

```
