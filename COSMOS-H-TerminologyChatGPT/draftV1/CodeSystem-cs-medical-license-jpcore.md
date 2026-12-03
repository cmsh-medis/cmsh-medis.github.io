# 34 資格・免許：JP Core MedicalLicenseCertificate CodeSystem - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **34 資格・免許：JP Core MedicalLicenseCertificate CodeSystem**

## CodeSystem: 34 資格・免許：JP Core MedicalLicenseCertificate CodeSystem (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-medical-license-jpcore | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHMedicalLicenseJpcoreCS |

 
説明自由文：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。 
コード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicalLicenseCertificate_CS 
出典の版・時点：1.1.1 
収載範囲：医療関連免許証明に関するコードシステム。（現在作成中、今後医療系免許に関する情報追加する予定です。） content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/ 
権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会 https://www.jami.jp/jamistd/ 
備考情報：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-medical-license-jpcore",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-medical-license-jpcore",
  "name" : "CosmosHMedicalLicenseJpcoreCS",
  "title" : "34 資格・免許：JP Core MedicalLicenseCertificate CodeSystem",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicalLicenseCertificate_CS\n\n出典の版・時点：1.1.1\n\n収載範囲：医療関連免許証明に関するコードシステム。（現在作成中、今後医療系免許に関する情報追加する予定です。）\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI)  一般社団法人日本医療情報学会 https://www.jami.jp/jamistd/\n\n備考情報：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。",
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
    "code" : "narcotics-practitioner",
    "display" : "麻薬施用者番号",
    "definition" : "各都道府県にて管理される麻薬施用に関する免許番号"
  },
  {
    "code" : "medical-registration",
    "display" : "医籍登録番号",
    "definition" : "厚労省が発行する医師免許に割り振られる登録番号"
  },
  {
    "code" : "dental-registration",
    "display" : "歯科医籍登録番号",
    "definition" : "厚労省が発行する歯科医師免許に割り振られる登録番号"
  }]
}

```
