# 73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC10感染症検査項目セット - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC10感染症検査項目セット**

## CodeSystem: 73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC10感染症検査項目セット (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-infection-lab-jlac10 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHInfectionLabJlac10CS |

 
説明自由文：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。 
コード体系URI：http://jpfhir.jp/fhir/clins/CodeSystem/JLAC10/JP_CLINS_ObsLabResult_InfectionLabo_CS 
出典の版・時点：2026.11 
収載範囲：CLINS 電子カルテ共有サービス用 JLAC10感染症検査項目セット content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：（一社）日本医療情報学会. CC BY-ND 4.0 
備考情報：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-infection-lab-jlac10",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-infection-lab-jlac10",
  "name" : "CosmosHInfectionLabJlac10CS",
  "title" : "73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC10感染症検査項目セット",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。\n\nコード体系URI：http://jpfhir.jp/fhir/clins/CodeSystem/JLAC10/JP_CLINS_ObsLabResult_InfectionLabo_CS\n\n出典の版・時点：2026.11\n\n収載範囲：CLINS 電子カルテ共有サービス用 JLAC10感染症検査項目セット\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：（一社）日本医療情報学会. CC BY-ND 4.0\n\n備考情報：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "hierarchyMeaning" : "grouped-by",
  "content" : "complete",
  "count" : 702,
  "property" : [{
    "code" : "source-6",
    "description" : "備考",
    "type" : "string"
  },
  {
    "code" : "source-7",
    "description" : "子概念あり",
    "type" : "string"
  },
  {
    "code" : "source-8",
    "description" : "属性:unitCode",
    "type" : "string"
  },
  {
    "code" : "source-9",
    "description" : "属性:unitDisplay",
    "type" : "string"
  },
  {
    "code" : "source-10",
    "description" : "属性:specimen",
    "type" : "string"
  },
  {
    "code" : "source-11",
    "description" : "属性:method",
    "type" : "string"
  },
  {
    "code" : "source-12",
    "description" : "属性:endOfValidDate",
    "type" : "string"
  },
  {
    "code" : "source-13",
    "description" : "日本語名称（出典収載）",
    "type" : "string"
  }],
  "concept" : [{
    "code" : "CORE-INFECTIONS",
    "property" : [{
      "code" : "source-6",
      "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
    },
    {
      "code" : "source-7",
      "valueString" : "true"
    }],
    "concept" : [{
      "code" : "STS-QLRESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E074000002306211",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002311711",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002211711",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002206211",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002306311",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074135102211711",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074135102311711",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002299911",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002399911",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002299811",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074135102299811",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074000002399811",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      },
      {
        "code" : "5E074135102399811",
        "display" : "梅毒STS(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定性)"
        }]
      }]
    },
    {
      "code" : "STS-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E074000002306201",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002206201",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002306301",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002399901",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002299901",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002299801",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      },
      {
        "code" : "5E074000002399801",
        "display" : "梅毒STS(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(定量)"
        }]
      }]
    },
    {
      "code" : "STS-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E074000002311705",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      },
      {
        "code" : "5E074000002211705",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      },
      {
        "code" : "5E074000002399905",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      },
      {
        "code" : "5E074000002299905",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      },
      {
        "code" : "5E074000002299805",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      },
      {
        "code" : "5E074000002399805",
        "display" : "梅毒STS(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒STS(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "TP-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E075000002302311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002305211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002205211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002306211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002305111",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002319011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002219011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000001819011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002206211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002305311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002205111",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002311711",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002211711",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002310311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002119011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002306311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002206311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002205311",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075135102219011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002304111",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075135102319011",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000001806211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002106211",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002310411",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000001899911",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002199911",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002299911",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002399911",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000001899811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075135101899811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002199811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002299811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075135102299811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075000002399811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      },
      {
        "code" : "5E075135102399811",
        "display" : "梅毒TP抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定性)"
        }]
      }]
    },
    {
      "code" : "TP-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E075000002306233",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002206233",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002305333",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002305233",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002205233",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002205133",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002305133",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{s_co_ratio}"
        },
        {
          "code" : "source-9",
          "valueString" : "S/CO"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002302333",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002205333",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002304133",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002299933",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002399933",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002299833",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5E075000002399833",
        "display" : "梅毒TP抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "TP-HQUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E075000002311705",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002211705",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002310305",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002219005",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002319005",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000001819005",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002119005",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000001806205",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002106205",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002310405",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002306205",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000001899905",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002199905",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002299905",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002399905",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000001899805",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002199805",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002299805",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      },
      {
        "code" : "5E075000002399805",
        "display" : "梅毒TP抗体(半定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(半定量)"
        }]
      }]
    },
    {
      "code" : "TP-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5E075000002306201",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002206201",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002306301",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002206301",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "SU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002399901",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002299901",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U"
        },
        {
          "code" : "source-9",
          "valueString" : "U"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002299801",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      },
      {
        "code" : "5E075000002399801",
        "display" : "梅毒TP抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "梅毒TP抗体(定量)"
        }]
      }]
    },
    {
      "code" : "HBs-AG-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016141002305211",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002302311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002202311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002305111",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002205111",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002205211",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002305311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002205311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002319011",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002219011",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141001819011",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002119011",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002310411",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002210411",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002306311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141001906311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002206311",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002299911",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002199911",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141001999911",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002211711",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002311711",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141001899911",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002399911",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141001899811",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002299811",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      },
      {
        "code" : "5F016141002399811",
        "display" : "HBs抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定性)"
        }]
      }]
    },
    {
      "code" : "HBs-AG-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016141002310405",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002210405",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "逆受身赤血球凝集反応(RPHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002211705",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002311705",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002299905",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002399905",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002299805",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      },
      {
        "code" : "5F016141002399805",
        "display" : "HBs抗原(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HBs-AG-OD",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016141002202304",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      },
      {
        "code" : "5F016141002302304",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      },
      {
        "code" : "5F016141002299904",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      },
      {
        "code" : "5F016141002399904",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      },
      {
        "code" : "5F016141002299804",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      },
      {
        "code" : "5F016141002399804",
        "display" : "HBs抗原(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(吸光度)"
        }]
      }]
    },
    {
      "code" : "HBs-AG-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016141002305201",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002302301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002202301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002305101",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002205101",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002205201",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002305301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002205301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002306301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141001906301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002206301",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002399901",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002299901",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141001999901",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002299801",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      },
      {
        "code" : "5F016141002399801",
        "display" : "HBs抗原(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "U/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(定量)"
        }]
      }]
    },
    {
      "code" : "HBs-AG-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016141002305133",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002205133",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002305231",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002205231",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002305233",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002205233",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002305333",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002205333",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002302331",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002202331",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002399933",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002299933",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002202333",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002302333",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002299831",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002399833",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002399831",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016141002299833",
        "display" : "HBs抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗原(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HBs-AB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016143002305211",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002205211",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002302311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002202311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002305311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002205311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002319011",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002305111",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002205111",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002219011",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002310311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002210311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002306311",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002299911",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002399911",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002299811",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      },
      {
        "code" : "5F016143002399811",
        "display" : "HBs抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定性)"
        }]
      }]
    },
    {
      "code" : "HBs-AB-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016143002310305",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F016143002210305",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "受身赤血球凝集反応(PHA法)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F016143002299905",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F016143002399905",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F016143002299805",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F016143002399805",
        "display" : "HBs抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HBs-AB-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016143002305201",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002205201",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002302301",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002202301",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002305301",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/L"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002205301",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/L"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002305101",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002205101",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002306301",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002399901",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002299901",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "m[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002299801",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      },
      {
        "code" : "5F016143002399801",
        "display" : "HBs抗体(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "mU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(定量)"
        }]
      }]
    },
    {
      "code" : "HBs-AB-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F016143002302333",
        "display" : "HBs抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016143002202333",
        "display" : "HBs抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016143002299933",
        "display" : "HBs抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F016143002399933",
        "display" : "HBs抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HBs抗体(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HCV-NQUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002387501",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_IU}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360000002287501",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_IU}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360000002388601",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "TMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360000002288601",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "[IU]/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "IU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "TMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360000002399901",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_IU}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360000002299901",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_IU}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogIU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302287501",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302288601",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "TMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302387501",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302388601",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "TMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302299901",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302399901",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302299801",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      },
      {
        "code" : "5F360145302399801",
        "display" : "HCV核酸増幅検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{Log_U}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "LogU/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定量)"
        }]
      }]
    },
    {
      "code" : "HCV-NRESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002387511",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360000002287511",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302287511",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302387511",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302299911",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302399911",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302299811",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      },
      {
        "code" : "5F360145302399811",
        "display" : "HCV核酸増幅検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV核酸増幅検査(定性)"
        }]
      }]
    },
    {
      "code" : "HCV-AG-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002305352",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360000002205352",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360000002299952",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002305111",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002302311",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002399911",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002399811",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002205111",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      },
      {
        "code" : "5F360150002299911",
        "display" : "HCV抗原検査(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定性)"
        }]
      }]
    },
    {
      "code" : "HCV-AG-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360150002305101",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002302301",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002399901",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002399801",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002205101",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002305201",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002205201",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      },
      {
        "code" : "5F360150002299901",
        "display" : "HCV抗原検査(定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-9",
          "valueString" : "fmol/L"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(定量)"
        }]
      }]
    },
    {
      "code" : "HCV-AG-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002305353",
        "display" : "HCV抗原検査(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205353",
        "display" : "HCV抗原検査(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002399953",
        "display" : "HCV抗原検査(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002299953",
        "display" : "HCV抗原検査(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原検査(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HCV-AB-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360151402211705",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F360151402311705",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F360151402299905",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F360151402399905",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F360151402299805",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F360151402399805",
        "display" : "HCV抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HCV-AB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002305111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002205111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002302311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002202311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002305311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002205311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002305354",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002205354",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002306211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002206211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002319011",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002219011",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002306311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002206311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000001906311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002399911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000002299911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360000001999911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151601999911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151601999811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151601906311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151102205111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802205311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151702205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302202311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702204111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802202311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151402211711",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702206211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151102305111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802305311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302302311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702304111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802302311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151402311711",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151602206311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151202202311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152102205311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148202202311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148502205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151902205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151502205111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152002205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151802205211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802205111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702306211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151602306311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151202302311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152102305311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148202302311",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148502305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151902305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151502305111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151702305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152002305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151802305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802305211",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802305111",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002299911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151202299911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802299911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002399911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702299911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702399911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802399911",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151602299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151202299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151102299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152102299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148202299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148502299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151902299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151502299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151702299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152002299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151802299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151402299811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151002399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148702399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151602399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151202399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151102399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148802399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152102399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148202399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360148502399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151902399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151502399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151702399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151302399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360152002399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151802399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      },
      {
        "code" : "5F360151402399811",
        "display" : "HCV抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(定性)"
        }]
      }]
    },
    {
      "code" : "HCV-AB-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002305133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002302331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002202331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002305333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002305355",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205355",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002306233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002206233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002306331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002206331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000001906331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002399933",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002299933",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002299931",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000001999931",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151601999931",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151601906331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151601999831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002302333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002202333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151102205133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802205331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148202202333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151502205133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151702205231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702205231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302202333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702204133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802202333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302205231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802205133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702206233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151102305133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802305331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148202302333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151502305133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302302333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702304133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "蛍光イムノアッセイ(FIA)_蛍光偏光イムノアッセイ(FPIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802302333",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802305133",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151602206331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151202202331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152102205331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148502205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151902205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151002205231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152002205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151802205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702205233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702306233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "ラテックス凝集比濁法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151602306331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151202302331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152102305331",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148502305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151902305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151702305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151002305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152002305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151802305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702305233",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802305231",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702299933",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151202299931",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802299933",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702399933",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802399931",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151602299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151202299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151102299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152102299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148202299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148502299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151902299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151502299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151702299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151002299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152002299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151802299833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302299831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151602399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151202399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151102399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152102399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148202399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148502399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151902399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151502399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151702399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148702399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151002399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360148802399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360152002399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151802399833",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360151302399831",
        "display" : "HCV抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗体(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HCV-AGAB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360000002305351",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360000002205351",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360150102305352",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学･生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360150102205352",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360150102399852",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360150102299952",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360150102299852",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360000002399951",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F360000002299951",
        "display" : "HCV抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(定性)"
        }]
      }]
    },
    {
      "code" : "HCV-AGAB-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F360150102205353",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002305356",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002205356",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360150102305353",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360150102299953",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360150102399953",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360150102299853",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360150102399853",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002399956",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F360000002299956",
        "display" : "HCV抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HCV抗原・抗体同時(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HIV-1-QUANT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F500000002287501",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      },
      {
        "code" : "5F500000002288601",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "TMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      },
      {
        "code" : "5F500000002299901",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{log_copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "Log copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      },
      {
        "code" : "5F500145302287501",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      },
      {
        "code" : "5F500145302299901",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      },
      {
        "code" : "5F500145302299801",
        "display" : "HIV-1(ウイルスRNA定量)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{copies}/mL"
        },
        {
          "code" : "source-9",
          "valueString" : "copies/mL"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量)"
        }]
      }]
    },
    {
      "code" : "HIV-1-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F500000002287511",
        "display" : "HIV-1(ウイルスRNA定量判定)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量判定)"
        }]
      },
      {
        "code" : "5F500145302287511",
        "display" : "HIV-1(ウイルスRNA定量判定)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "リアルタイムRT-PCR法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量判定)"
        }]
      },
      {
        "code" : "5F500145302299911",
        "display" : "HIV-1(ウイルスRNA定量判定)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量判定)"
        }]
      },
      {
        "code" : "5F500145302299811",
        "display" : "HIV-1(ウイルスRNA定量判定)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1(ウイルスRNA定量判定)"
        }]
      }]
    },
    {
      "code" : "HIV-1P24AG-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560000001919052",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560155001999952",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560155001999852",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560155002219052",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002205211",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学･生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560000002319052",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560000002219052",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560000002119052",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512000002305211",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512000002205211",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002305211",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学･生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002299911",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002399911",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002299811",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560155002299852",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F512141002399811",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560155002399852",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      },
      {
        "code" : "5F560000002199952",
        "display" : "HIV-1p24抗原(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(定性)"
        }]
      }]
    },
    {
      "code" : "HIV-1P24AG-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F512141002205233",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学･生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560000002305352",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "20260914"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560000002205352",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "20260914"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512000002305233",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512000002205233",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512141002305233",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学･生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512141002299933",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512141002399933",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512141002299833",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F512141002399833",
        "display" : "HIV-1p24抗原(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1p24抗原(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HIV-1P2AB-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560143002311705",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F560143002211705",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F560143002299905",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F560143002399905",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F560143002299805",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F560143002399805",
        "display" : "HIV-1+2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HIV-1P2AB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560143002305211",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002205211",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560155002319053",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560155002219053",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002305111",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002205111",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002311711",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002211711",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560155002119053",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002206311",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002199953",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "毛細管血"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560155001919053",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143001906311",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143001999911",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143001919011",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002219011",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002319011",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "イムノクロマトグラフィ法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002306311",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143001999811",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002299911",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002399911",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002299811",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      },
      {
        "code" : "5F560143002399811",
        "display" : "HIV-1+2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(定性)"
        }]
      }]
    },
    {
      "code" : "HIV-1P2AB-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560143002305233",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002205233",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002305353",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "20260914"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205353",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "20260914"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002206333",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143001906333",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143001906331",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143001999931",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002305133",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002205133",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002205131",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002205231",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002305131",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002306331",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143001999831",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "全血(添加物入り)"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002206331",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "免疫比朧法(ネフェロメトリー)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002305231",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20250715"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002299931",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002299933",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399931",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002299831",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002299833",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399831",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399833",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399853",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399953",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560143002399933",
        "display" : "HIV-1+2抗体(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗体(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HIV-1P24AGAB-OD",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560155002202304",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      },
      {
        "code" : "5F560155002302304",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)_IEMA法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      },
      {
        "code" : "5F560155002299904",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      },
      {
        "code" : "5F560155002399904",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      },
      {
        "code" : "5F560155002299804",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      },
      {
        "code" : "5F560155002399804",
        "display" : "HIV-1+2抗原・抗体同時(吸光度)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{absorbance}"
        },
        {
          "code" : "source-9",
          "valueString" : "吸光度"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(吸光度)"
        }]
      }]
    },
    {
      "code" : "HIV-1P24AGAB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560155002305211",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002205211",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002305111",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002205111",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002305311",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002205311",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002305356",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002205356",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002302311",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002202311",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155003305211",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血液ろ紙"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002299911",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002399911",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002299811",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002399811",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155002399851",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      },
      {
        "code" : "5F560155003399911",
        "display" : "HIV-1+2抗原・抗体同時(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血液ろ紙"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(定性)"
        }]
      }]
    },
    {
      "code" : "HIV-1P24AGAB-POS-COI",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F560155002305233",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205233",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{index}"
        },
        {
          "code" : "source-9",
          "valueString" : "index"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002305133",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{s_co_ratio}"
        },
        {
          "code" : "source-9",
          "valueString" : "S/CO"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205133",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{s_co_ratio}"
        },
        {
          "code" : "source-9",
          "valueString" : "S/CO"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002305333",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205333",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ（ＥＣＬＩＡ）"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002302333",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002202333",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "エンザイムイムノアッセイ(EIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002299933",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155003305233",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血液ろ紙"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205331",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(ECLIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002205231",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002399933",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002299833",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002299831",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002399833",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002399831",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155002305231",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "化学・生物発光イムノアッセイ(CLEIA)"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      },
      {
        "code" : "5F560155003399933",
        "display" : "HIV-1+2抗原・抗体同時(陽性コントロール比)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{C.O.I}"
        },
        {
          "code" : "source-9",
          "valueString" : "COI"
        },
        {
          "code" : "source-10",
          "valueString" : "血液ろ紙"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "99999999"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1+2抗原・抗体同時(陽性コントロール比)"
        }]
      }]
    },
    {
      "code" : "HIV-1-AB-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F500143002299905",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F500143002399905",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F500143002211705",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F500143002311705",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F500143002299805",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F500143002399805",
        "display" : "HIV-1抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HIV-1-AB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F500143002299911",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      },
      {
        "code" : "5F500143002399911",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      },
      {
        "code" : "5F500143002211711",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      },
      {
        "code" : "5F500143002311711",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      },
      {
        "code" : "5F500143002299811",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      },
      {
        "code" : "5F500143002399811",
        "display" : "HIV-1抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-1抗体(定性)"
        }]
      }]
    },
    {
      "code" : "HIV-2-AB-DIL",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F550143002299905",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F550143002399905",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F550143002211705",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F550143002311705",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F550143002299805",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      },
      {
        "code" : "5F550143002399805",
        "display" : "HIV-2抗体(希釈倍率)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "{dilution}"
        },
        {
          "code" : "source-9",
          "valueString" : "倍"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(希釈倍率)"
        }]
      }]
    },
    {
      "code" : "HIV-2-AB-RESULT",
      "property" : [{
        "code" : "source-6",
        "valueString" : "出典でdisplayが未設定。階層用コードまたは出典欠損。"
      },
      {
        "code" : "source-7",
        "valueString" : "true"
      }],
      "concept" : [{
        "code" : "5F550143002299911",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      },
      {
        "code" : "5F550143002399911",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "その他の測定法"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      },
      {
        "code" : "5F550143002211711",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      },
      {
        "code" : "5F550143002311711",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "粒子凝集反応"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      },
      {
        "code" : "5F550143002299811",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血漿"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      },
      {
        "code" : "5F550143002399811",
        "display" : "HIV-2抗体(定性)",
        "property" : [{
          "code" : "source-8",
          "valueString" : "-"
        },
        {
          "code" : "source-9",
          "valueString" : "定性･判定"
        },
        {
          "code" : "source-10",
          "valueString" : "血清"
        },
        {
          "code" : "source-11",
          "valueString" : "測定法を問わず"
        },
        {
          "code" : "source-12",
          "valueString" : "20260812"
        },
        {
          "code" : "source-13",
          "valueString" : "HIV-2抗体(定性)"
        }]
      }]
    }]
  }]
}

```
