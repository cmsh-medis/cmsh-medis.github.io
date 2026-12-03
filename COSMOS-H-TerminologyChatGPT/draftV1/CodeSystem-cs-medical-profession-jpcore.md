# 34 資格・免許：JP Core Practitioner Role CodeSystem - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **34 資格・免許：JP Core Practitioner Role CodeSystem**

## CodeSystem: 34 資格・免許：JP Core Practitioner Role CodeSystem (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-medical-profession-jpcore | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHMedicalProfessionJpcoreCS |

 
説明自由文：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。 
コード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_PractitionerRole_CS 
出典の版・時点：1.1.1 
収載範囲：実施者のロール（役割・職種））を示すコード content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：Copyright FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会NeXEHRS課題研究会FHIR日本実装検討WG 
備考情報：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-medical-profession-jpcore",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-medical-profession-jpcore",
  "name" : "CosmosHMedicalProfessionJpcoreCS",
  "title" : "34 資格・免許：JP Core Practitioner Role CodeSystem",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_PractitionerRole_CS\n\n出典の版・時点：1.1.1\n\n収載範囲：実施者のロール（役割・職種））を示すコード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会NeXEHRS課題研究会FHIR日本実装検討WG\n\n備考情報：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 40,
  "concept" : [{
    "code" : "JPR10000",
    "display" : "医師"
  },
  {
    "code" : "JPR10100",
    "display" : "研修医"
  },
  {
    "code" : "JPR10101",
    "display" : "研修医（１年目）"
  },
  {
    "code" : "JPR10102",
    "display" : "研修医（２年目）"
  },
  {
    "code" : "JPR10200",
    "display" : "歯科医師"
  },
  {
    "code" : "JPR10300",
    "display" : "非常勤医師"
  },
  {
    "code" : "JPR10400",
    "display" : "登録医"
  },
  {
    "code" : "JPR10500",
    "display" : "医学生"
  },
  {
    "code" : "JPR20000",
    "display" : "看護師"
  },
  {
    "code" : "JPR20001",
    "display" : "看護師（学生・実習生）"
  },
  {
    "code" : "JPR20100",
    "display" : "准看護師"
  },
  {
    "code" : "JPR20200",
    "display" : "看護助手"
  },
  {
    "code" : "JPR20300",
    "display" : "保健師"
  },
  {
    "code" : "JPR20400",
    "display" : "助産師"
  },
  {
    "code" : "JPR20600",
    "display" : "介護士"
  },
  {
    "code" : "JPR20700",
    "display" : "歯科技工士"
  },
  {
    "code" : "JPR20800",
    "display" : "歯科衛生士"
  },
  {
    "code" : "JPR30000",
    "display" : "薬剤師"
  },
  {
    "code" : "JPR30100",
    "display" : "臨床検査技師"
  },
  {
    "code" : "JPR30200",
    "display" : "診療放射線技師"
  },
  {
    "code" : "JPR30300",
    "display" : "臨床工学技士"
  },
  {
    "code" : "JPR30400",
    "display" : "理学療法士"
  },
  {
    "code" : "JPR30500",
    "display" : "作業療法士"
  },
  {
    "code" : "JPR30600",
    "display" : "言語聴覚士"
  },
  {
    "code" : "JPR30700",
    "display" : "視能訓練士"
  },
  {
    "code" : "JPR30800",
    "display" : "臨床心理士"
  },
  {
    "code" : "JPR30900",
    "display" : "管理栄養士"
  },
  {
    "code" : "JPR40000",
    "display" : "栄養士"
  },
  {
    "code" : "JPR50000",
    "display" : "事務職"
  },
  {
    "code" : "JPR50100",
    "display" : "医事会計"
  },
  {
    "code" : "JPR50200",
    "display" : "診療情報管理士"
  },
  {
    "code" : "JPR50300",
    "display" : "医療社会福祉士（ＭＳＷ）"
  },
  {
    "code" : "JPR70100",
    "display" : "治験依頼者"
  },
  {
    "code" : "JPR70200",
    "display" : "大学教員"
  },
  {
    "code" : "JPR80100",
    "display" : "臨床開発モニター"
  },
  {
    "code" : "JPR80200",
    "display" : "閲覧用"
  },
  {
    "code" : "JPR90100",
    "display" : "他専門職"
  },
  {
    "code" : "JPR90200",
    "display" : "その他"
  },
  {
    "code" : "JPR90908",
    "display" : "ベンダーＳＥ"
  },
  {
    "code" : "JPR90909",
    "display" : "システム管理者"
  }]
}

```
