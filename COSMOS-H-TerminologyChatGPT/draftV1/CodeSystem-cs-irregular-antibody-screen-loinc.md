# 31 不規則抗体：LOINC LL360-9 陽性／陰性 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **31 不規則抗体：LOINC LL360-9 陽性／陰性**

## CodeSystem: 31 不規則抗体：LOINC LL360-9 陽性／陰性 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-irregular-antibody-screen-loinc | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHIrregularAntibodyScreenLoincCS |

 
説明自由文：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license 
コード体系URI：http://loinc.org 
出典の版・時点：LOINC公開回答リスト 
収載範囲：LL360-9全2値 
引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL360-9/ 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-irregular-antibody-screen-loinc",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-irregular-antibody-screen-loinc",
  "name" : "CosmosHIrregularAntibodyScreenLoincCS",
  "title" : "31 不規則抗体：LOINC LL360-9 陽性／陰性",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license\n\nコード体系URI：http://loinc.org\n\n出典の版・時点：LOINC公開回答リスト\n\n収載範囲：LL360-9全2値\n\n引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL360-9/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 2,
  "concept" : [{
    "code" : "LA6576-8",
    "display" : "Positive"
  },
  {
    "code" : "LA6577-6",
    "display" : "Negative"
  }]
}

```
