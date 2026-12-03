# 21 生存/死亡：J-MIX 死亡区分表 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **21 生存/死亡：J-MIX 死亡区分表**

## CodeSystem: 21 生存/死亡：J-MIX 死亡区分表 (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-alive-deceased-jmix | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHAliveDeceasedJmixCS |

 
説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。 
コード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。 
出典の版・時点：第1版（2000年） 
収載範囲：出典の当該表全件 
引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-alive-deceased-jmix",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-alive-deceased-jmix",
  "name" : "CosmosHAliveDeceasedJmixCS",
  "title" : "21 生存/死亡：J-MIX 死亡区分表",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：第1版（2000年）\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。",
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
    "code" : "D",
    "display" : "死亡"
  },
  {
    "code" : "L",
    "display" : "生存"
  },
  {
    "code" : "U",
    "display" : "不明"
  }]
}

```
