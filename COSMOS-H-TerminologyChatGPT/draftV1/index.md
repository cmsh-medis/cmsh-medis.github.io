# COSMOS-H 共通領域 Terminology Draft Sample 概要 - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* **COSMOS-H 共通領域 Terminology Draft Sample 概要**

## COSMOS-H 共通領域 Terminology Draft Sample 概要

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/ImplementationGuide/cosmos-h.common.terminology | *Version*:0.1.0 |
| Draft as of 2026-12-02 | *Computable Name*:CosmosHCommonTerminologyDraftSample |

### COSMOS-H Common Terminology Draft Sample

共通領域のコードマスターをFHIR R4のCodeSystemとValueSetとして収載したドラフトです。

* CodeSystem：80件
* ValueSet：14件
* ベースコード：14571件

本IGのcanonicalは仮のURLです。各CodeSystemは元標準そのものではなく、提供された表をローカル体系として定義したものです。元標準のURIは各リソースの説明を参照してください。公開前に利用条件・意味・識別子を確認してください。



## Resource Content

```json
{
  "resourceType" : "ImplementationGuide",
  "id" : "cosmos-h.common.terminology",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/ImplementationGuide/cosmos-h.common.terminology",
  "version" : "0.1.0",
  "name" : "CosmosHCommonTerminologyDraftSample",
  "title" : "COSMOS-H 共通領域 Terminology Draft Sample",
  "status" : "draft",
  "date" : "2026-12-02",
  "publisher" : "COSMOS-H (Draft Sample)",
  "description" : "COSMOS-H Common Terminology Draft Sample",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "packageId" : "cosmos-h.common.terminology",
  "license" : "CC0-1.0",
  "fhirVersion" : ["4.0.1"],
  "dependsOn" : [{
    "id" : "hl7tx",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on HL7 Terminology"
    }],
    "uri" : "http://terminology.hl7.org/ImplementationGuide/hl7.terminology",
    "packageId" : "hl7.terminology.r4",
    "version" : "7.5.0"
  },
  {
    "id" : "hl7ext",
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/implementationguide-dependency-comment",
      "valueMarkdown" : "Automatically added as a dependency - all IGs depend on the HL7 Extension Pack"
    }],
    "uri" : "http://hl7.org/fhir/extensions/ImplementationGuide/hl7.fhir.uv.extensions",
    "packageId" : "hl7.fhir.uv.extensions.r4",
    "version" : "5.4.1"
  }],
  "definition" : {
    "extension" : [{
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/expansion-parameters",
      "valueReference" : {
        "reference" : "Parameters/expansion-parameters"
      }
    },
    {
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-internal-dependency",
      "valueCode" : "hl7.fhir.uv.tools.r4#1.3.0"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "copyrightyear"
      },
      {
        "url" : "value",
        "valueString" : "2026+"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "releaselabel"
      },
      {
        "url" : "value",
        "valueString" : "Draft"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "i18n-default-lang"
      },
      {
        "url" : "value",
        "valueString" : "ja"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-expansion-params"
      },
      {
        "url" : "value",
        "valueString" : "../../input/_resources/exp-params.json"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "active-tables"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-version"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-copyright"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-publisher"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-contact"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-license"
      },
      {
        "url" : "value",
        "valueString" : "false"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-jurisdiction"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "show-inherited-invariants"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "usage-stats-opt-out"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludexml"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludejson"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludettl"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludemap"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "no-validate"
      },
      {
        "url" : "value",
        "valueString" : "*/hl7.fhir.jp.core"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "autoload-resources"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid"
      },
      {
        "url" : "value",
        "valueString" : "template/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-liquid"
      },
      {
        "url" : "value",
        "valueString" : "input/liquid"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-qa"
      },
      {
        "url" : "value",
        "valueString" : "temp/qa"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-temp"
      },
      {
        "url" : "value",
        "valueString" : "temp/pages"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-output"
      },
      {
        "url" : "value",
        "valueString" : "output"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-suppressed-warnings"
      },
      {
        "url" : "value",
        "valueString" : "input/ignoreWarnings.txt"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "path-history"
      },
      {
        "url" : "value",
        "valueString" : "https://example.org/fhir/cosmos-h/common-terminology/history.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-html"
      },
      {
        "url" : "value",
        "valueString" : "template-page.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "template-md"
      },
      {
        "url" : "value",
        "valueString" : "template-page-md.html"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-context"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "apply-wg"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "fmm-definition"
      },
      {
        "url" : "value",
        "valueString" : "http://hl7.org/fhir/versions.html#maturity"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "propagate-status"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "excludelogbinaryformat"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    },
    {
      "extension" : [{
        "url" : "code",
        "valueCode" : "tabbed-snapshots"
      },
      {
        "url" : "value",
        "valueString" : "true"
      }],
      "url" : "http://hl7.org/fhir/tools/StructureDefinition/ig-parameter"
    }],
    "resource" : [{
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-gender-hl7v2-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-gender-hl7v2-1"
      },
      "name" : "01 J-MIX性別区分表のM/F",
      "description" : "https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\nJ-MIX T0001のM/FとHL7表0001の同コード・同性別を照合した共通部分。コード変換は行っていない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-gender-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-gender-fhir"
      },
      "name" : "01 性別：AdministrativeGender",
      "description" : "説明自由文：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。\n\nコード体系URI：http://hl7.org/fhir/administrative-gender\n\n出典の版・時点：4.0.1\n\n収載範囲：The gender of a person used for administrative purposes.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-administrative-gender.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：FHIR Patient.genderの4値。Administrative gender。性自認や生物学的性の別属性とは区別。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-gender-jmix.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-gender-jmix"
      },
      "name" : "01 性別：J-MIX 性別区分表",
      "description" : "説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：第1版（2000年）\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-gender-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-gender-hl7v2"
      },
      "name" : "01 性別：v2 SEX",
      "description" : "説明自由文：v2 SEX\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0001\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0001 ( SEX)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0001/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-gender-receipt.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-gender-receipt"
      },
      "name" : "01 性別：診療報酬請求 性別",
      "description" : "説明自由文：請求上の性別コード。FHIRのmale/femaleとの変換表ではなく独立体系。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：公開配布物に記載の版。取得日2026-11-30。\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/web/t_doc?dataId=00tb0188&dataType=1&pageNo=1\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：請求上の性別コード。FHIRのmale/femaleとの変換表ではなく独立体系。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-nationality-iso-alpha2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-nationality-iso-alpha2"
      },
      "name" : "02 国籍：iso3166-part1-2",
      "description" : "説明自由文：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。\n\nコード体系URI：urn:iso:std:iso:3166-2\n\n出典の版・時点：1.1.1\n\n収載範囲：iso3166-part1-N 2letters code\ncontent=complete。再帰的に全階層を展開。 補充後249件。補正・補充した行は備考と原出典表示名を参照。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n不足コード・表示名の補正: https://unstats.un.org/unsd/methodology/m49/overview\nISO告示: https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/newsletter_v-9_aland_islands.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-nationality-iso-alpha3.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-nationality-iso-alpha3"
      },
      "name" : "02 国籍：iso3166-part1-3",
      "description" : "説明自由文：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。\n\nコード体系URI：urn:iso:std:iso:3166-3\n\n出典の版・時点：1.1.1\n\n収載範囲：iso3166-part1-N 3letters code\ncontent=complete。再帰的に全階層を展開。 補充後249件。補正・補充した行は備考と原出典表示名を参照。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n不足コード・表示名の補正: https://unstats.un.org/unsd/methodology/m49/overview\nISO告示: https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/newsletter_v-9_aland_islands.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-nationality-iso-numeric.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-nationality-iso-numeric"
      },
      "name" : "02 国籍：iso3166-part1-N",
      "description" : "説明自由文：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。\n\nコード体系URI：urn:iso:std:iso:3166-N\n\n出典の版・時点：1.1.1\n\n収載範囲：iso3166-part1-N 3digits numeric code\ncontent=complete。再帰的に全階層を展開。 補充後249件。補正・補充した行は備考と原出典表示名を参照。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n不足コード・表示名の補正: https://unstats.un.org/unsd/methodology/m49/overview\nISO告示: https://www.iso.org/files/live/sites/isoorg/files/archive/pdf/en/newsletter_v-9_aland_islands.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：国籍を表す際の国・地域コードとして採用。国籍未確認や無国籍を国コードで代用しない。 JP配布表の表示名連結等を国連公表表で補正し、欠けていたÅland IslandsのALA/248をISO・国連出典付きで補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-language-bcp47.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-language-bcp47"
      },
      "name" : "03 使用言語：urn:ietf:bcp:47 Lanuage CodeSystem",
      "description" : "説明自由文：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。\n\nコード体系URI：urn:ietf:bcp:47\n\n出典の版・時点：2.0.1\n\n収載範囲：urn:ietf:bcp:47 Lanuage CodeSystem\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI)  一般社団法人日本医療情報学会\n\n備考情報：JP公開コード表の57言語タグ。BCP47全生成可能タグを列挙するものではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-prefecture-jpcore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-prefecture-jpcore"
      },
      "name" : "05 都道府県：JP Core PrefectureNumber CodeSystem",
      "description" : "説明自由文：JP Core PrefectureNumber CodeSystem\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/PrefectureNo-2digits\n\n出典の版・時点：1.1.1\n\n収載範囲：全国地方公共団体コードの都道府県コード（ISO 3166-2:JP）\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-relationship-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-relationship-hl7v2"
      },
      "name" : "06 本人との続柄：v2 Relationship",
      "description" : "説明自由文：v2 Relationship\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0063\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0063 ( Relationship)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0063/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-smoking-snomed-uscore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-smoking-snomed-uscore"
      },
      "name" : "07 喫煙歴：US Core Smoking Status",
      "description" : "説明自由文：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。\n\nコード体系URI：http://snomed.info/sct\n\n出典の版・時点：US Core 3.1.1\n\n収載範囲：公開ValueSetの明示列挙コンセプト全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.hl7.org/fhir/us/core/STU3.1.1/ValueSet-us-core-observation-smokingstatus.html\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：SNOMED CT全体ではなく、公開ValueSetの収載範囲をベースとして転記。SNOMED CTの利用条件は出典参照。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-smoking-history-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-smoking-history-hl7yn"
      },
      "name" : "07 喫煙歴：v2 Y/N Indicator",
      "description" : "説明自由文：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：過去の喫煙習慣の有無。J-MIX MD0012870に相当する項目の値域として選定。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-alcohol-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-alcohol-hl7yn"
      },
      "name" : "08 飲酒：v2 Y/N Indicator",
      "description" : "説明自由文：現在の飲酒習慣の有無。頻度・量は別属性で管理。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：現在の飲酒習慣の有無。頻度・量は別属性で管理。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-alcohol-type-jfagy-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-alcohol-type-jfagy-1"
      },
      "name" : "09 飲酒の種類（抽出案）",
      "description" : "https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n本成果物の抽出案。酒類分類から分類親のアルコール飲料、エチルアルコール、みりんを除いた16コード。公式飲酒調査ValueSetではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-alcohol-type-jfagy.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-alcohol-type-jfagy"
      },
      "name" : "09 飲酒の種類：飲酒の種類の基礎コード（JFAGY酒類分類）",
      "description" : "説明自由文：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_JfagyFoodAllergen_CS\n\n出典の版・時点：2026.9.25\n\n収載範囲：JFAGY食品分類の酒類配下からビール酵母を除く19コードを収載。食品全体のコード表は収載しない。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright 東京大学大学院医学系研究科医療情報学分野, 一般社団法人日本医療情報学会\n\n備考情報：飲酒種類専用の公式表ではなく、標準食品コードの酒類分類を選定。ベースには分類上のエチルアルコール・みりんも含む。派生は飲酒記録用の抽出案。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-care-eligibility-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-care-eligibility-hl7yn"
      },
      "name" : "10 要介護該当可否：v2 Y/N Indicator",
      "description" : "説明自由文：要介護該当の有無。認定状態の不明と非該当を区別。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：要介護該当の有無。認定状態の不明と非該当を区別。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-care-grade.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-care-grade"
      },
      "name" : "11 要介護度：要介護状態区分コード（035）",
      "description" : "説明自由文：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026-03-24\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/d12bde7e-a950-493b-987c-0f8d4bbd1b6b/e3e34c7d/20260324_laws_notice_text_01.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：介護保険標準仕様のコードID035。状態コードを含み、すべてが介護度ではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-consciousness-jcs.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-consciousness-jcs"
      },
      "name" : "12 意識レベル：Japan Coma Scale（JCS）",
      "description" : "説明自由文：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：JCS数値本体10値。付記R/I/Aの組合せ文字列は未列挙。\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DPC調査説明資料のJCS。R/I/A付記は状態修飾であり、ここでは数値本体を収載。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-breastfeeding-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-breastfeeding-hl7yn"
      },
      "name" : "13 授乳婦：v2 Y/N Indicator",
      "description" : "説明自由文：授乳中の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：授乳中の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-physical-disability-grade.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-physical-disability-grade"
      },
      "name" : "14 身体障害者障害等級：身体障害者障害程度等級",
      "description" : "説明自由文：法定等級の数値をコードとして転記。独自のFHIR canonicalは割り当てていない。7級単独は手帳交付対象外。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：公開配布物に記載の版。取得日2026-11-30。\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/10901000/001632248.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：法定等級の数値をコードとして転記。独自のFHIR canonicalは割り当てていない。7級単独は手帳交付対象外。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-mental-disability-grade.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-mental-disability-grade"
      },
      "name" : "15 精神障害者障害等級：精神障害者保健福祉手帳 障害等級",
      "description" : "説明自由文：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：公開配布物に記載の版。取得日2026-11-30。\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/web/t_doc?dataId=00ta4614&dataType=1\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：法定等級の数値を転記。独自のFHIR canonicalは割り当てていない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-alive-deceased-jmix.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-alive-deceased-jmix"
      },
      "name" : "21 生存/死亡：J-MIX 死亡区分表",
      "description" : "説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：第1版（2000年）\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-patient-outcome-hl70241.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-patient-outcome-hl70241"
      },
      "name" : "22 転帰区分：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem",
      "description" : "説明自由文：JP Core Condition Disease Outcome HL7 Table 0241 - Patient Outcome CodeSystem\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/HL70241\n\n出典の版・時点：1.0.0\n\n収載範囲：HL7表0241-Patient Outcome コードシステム\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright HL7 Japan (出典：HL7-0241)\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-discharge-disposition-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-discharge-disposition-fhir"
      },
      "name" : "23 退院時転帰（退院理由）：Discharge disposition",
      "description" : "説明自由文：退院理由・退院先を含むFHIR退院区分。病名転帰とは別。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/discharge-disposition\n\n出典の版・時点：4.0.1\n\n収載範囲：This value set defines a set of codes that can be used to where the patient left the hospital.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-discharge-disposition.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：退院理由・退院先を含むFHIR退院区分。病名転帰とは別。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-discharge-outcome-dpc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-discharge-outcome-dpc"
      },
      "name" : "23 退院時転帰（退院理由）：DPC 退院時転帰",
      "description" : "説明自由文：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：取得したDPC調査説明資料の版に固定。治癒と軽快を1にまとめる定義。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-bone-marrow-transplant-history-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-bone-marrow-transplant-history-hl7yn"
      },
      "name" : "26 骨髄移植：v2 Y/N Indicator",
      "description" : "説明自由文：骨髄移植歴の有無。移植の種類は別属性。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：骨髄移植歴の有無。移植の種類は別属性。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-radiotherapy-history-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-radiotherapy-history-hl7yn"
      },
      "name" : "27 放射線治療歴：v2 Y/N Indicator",
      "description" : "説明自由文：放射線治療歴の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：放射線治療歴の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-radiation-exposure-history-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-radiation-exposure-history-hl7yn"
      },
      "name" : "28 被爆歴：v2 Y/N Indicator",
      "description" : "説明自由文：被爆歴（原爆等）の有無。放射線治療歴と区別。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：被爆歴（原爆等）の有無。放射線治療歴と区別。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-abo-loinc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-abo-loinc"
      },
      "name" : "29 ABO血液型：ABO血液型（LOINC LL2419-1）",
      "description" : "説明自由文：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。\n\nコード体系URI：http://loinc.org\n\n出典の版・時点：LOINC 2.81\n\n収載範囲：回答リストLL2419-1全4値\n\n引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL2419-1/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：LOINC全体ではなく当該回答リストの全4概念を採用。https://loinc.org/license を参照。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-rhd-loinc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-rhd-loinc"
      },
      "name" : "30 RhD血液型：LOINC LL360-9 陽性／陰性",
      "description" : "説明自由文：RhD判定の陽性・陰性。検査項目は別に指定。 LOINC利用条件: https://loinc.org/license\n\nコード体系URI：http://loinc.org\n\n出典の版・時点：LOINC公開回答リスト\n\n収載範囲：LL360-9全2値\n\n引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL360-9/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：RhD判定の陽性・陰性。検査項目は別に指定。 LOINC利用条件: https://loinc.org/license",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-irregular-antibody-screen-loinc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-irregular-antibody-screen-loinc"
      },
      "name" : "31 不規則抗体：LOINC LL360-9 陽性／陰性",
      "description" : "説明自由文：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license\n\nコード体系URI：http://loinc.org\n\n出典の版・時点：LOINC公開回答リスト\n\n収載範囲：LL360-9全2値\n\n引用ベースとなったマスタ出典名またはURL：https://loinc.org/LL360-9/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：不規則抗体スクリーニングの判定値として選定。抗体同定名の一覧ではない。 LOINC利用条件: https://loinc.org/license",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-transfusion-history-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-transfusion-history-hl7yn"
      },
      "name" : "32 輸血歴：v2 Y/N Indicator",
      "description" : "説明自由文：輸血歴の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：輸血歴の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-transfusion-adverse-reaction.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-transfusion-adverse-reaction"
      },
      "name" : "33 輸血副作用：v2 Transfusion Adverse Reaction",
      "description" : "説明自由文：v2 Transfusion Adverse Reaction\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0514\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0514 ( Transfusion Adverse Reaction)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0514/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-medical-license-jpcore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-medical-license-jpcore"
      },
      "name" : "34 資格・免許：JP Core MedicalLicenseCertificate CodeSystem",
      "description" : "説明自由文：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_MedicalLicenseCertificate_CS\n\n出典の版・時点：1.1.1\n\n収載範囲：医療関連免許証明に関するコードシステム。（現在作成中、今後医療系免許に関する情報追加する予定です。）\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI)  一般社団法人日本医療情報学会 https://www.jami.jp/jamistd/\n\n備考情報：JP Coreが定義する免許証識別子の種類3件。全医療職種の資格網羅表ではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-medical-profession-jpcore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-medical-profession-jpcore"
      },
      "name" : "34 資格・免許：JP Core Practitioner Role CodeSystem",
      "description" : "説明自由文：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。\n\nコード体系URI：http://jpfhir.jp/fhir/core/CodeSystem/JP_PractitionerRole_CS\n\n出典の版・時点：1.1.1\n\n収載範囲：実施者のロール（役割・職種））を示すコード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会NeXEHRS課題研究会FHIR日本実装検討WG\n\n備考情報：医療従事者の職種・役割分類40件。免許証の種類や免許番号とは別に管理する。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-clinical-department-service.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-clinical-department-service"
      },
      "name" : "37 診療部門：v2 Hospital service",
      "description" : "説明自由文：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0069\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0069 ( Hospital service)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0069/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Hospital Serviceの標準分類。施設内の実組織コードは別途必要。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-clinical-specialty-ssmix.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-clinical-specialty-ssmix"
      },
      "name" : "39 診療科：JP Core Department SS-MIX CodeSystem",
      "description" : "説明自由文：JP Core Department SS-MIX CodeSystem\n\nコード体系URI：http://jami.jp/SS-MIX2/CodeSystem/ClinicalDepartment\n\n出典の版・時点：1.1.1\n\n収載範囲：SS-MIX統一診療科コード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright Japan Association of Medical Informatics (JAMI)  一般社団法人日本医療情報学会\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-clinical-specialty-eprescription.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-clinical-specialty-eprescription"
      },
      "name" : "39 診療科：MHLW 厚労省電子処方CDA規格別表10 診療科コード",
      "description" : "説明自由文：MHLW 厚労省電子処方CDA規格別表10 診療科コード\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/MedicationRequestDepartment\n\n出典の版・時点：1.1.1\n\n収載範囲：厚労省電子処方CDA規格別表10 診療科コード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-insurance-eprescription.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-insurance-eprescription"
      },
      "name" : "40 保険種別：MHLW 厚労省電子処方CDA規格別表11 保険種別コード",
      "description" : "説明自由文：MHLW 厚労省電子処方CDA規格別表11 保険種別コード\n\nコード体系URI：http://jpfhir.jp/fhir/core/mhlw/CodeSystem/InsuranceMajorCategory\n\n出典の版・時点：1.1.1\n\n収載範囲：厚労省電子処方CDA規格別表11 保険種別コード\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-appointment-status.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-appointment-status"
      },
      "name" : "43 予約ステータス：AppointmentStatus",
      "description" : "説明自由文：AppointmentStatus\n\nコード体系URI：http://hl7.org/fhir/appointmentstatus\n\n出典の版・時点：4.0.1\n\n収載範囲：The free/busy status of an appointment.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-appointmentstatus.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-appointment-priority-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-appointment-priority-hl7v2"
      },
      "name" : "44 予約優先度：v2 Visit priority code",
      "description" : "説明自由文：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0217\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0217 ( Visit priority code)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0217/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：来院予約の優先区分にHL7 Visit Priorityを選定。FHIR Appointment.priorityの数値と自動同一視しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-visit-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-visit-status-fhir"
      },
      "name" : "45 来院状態：EncounterStatus",
      "description" : "説明自由文：来院から診療終了までのEncounter状態。\n\nコード体系URI：http://hl7.org/fhir/encounter-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Current state of the encounter.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：来院から診療終了までのEncounter状態。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-reception-status-fhir-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-reception-status-fhir-1"
      },
      "name" : "46 受付に関係する状態（抽出案）",
      "description" : "https://hl7.org/fhir/R4/codesystem-appointmentstatus.html\n本成果物で作成した受付用抽出案。標準ValueSetとして公開された集合ではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-reception-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-reception-status-fhir"
      },
      "name" : "46 診療受付状態：AppointmentStatus",
      "description" : "説明自由文：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。\n\nコード体系URI：http://hl7.org/fhir/appointmentstatus\n\n出典の版・時点：4.0.1\n\n収載範囲：The free/busy status of an appointment.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-appointmentstatus.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：診療受付を含む予約状態。受付済みはchecked-in、到着はarrived。独自の受付進捗とは区別。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-first-repeat-visit-jmix.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-first-repeat-visit-jmix"
      },
      "name" : "47 初再診区分：J-MIX 初再診区分表",
      "description" : "説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：第1版（2000年）\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-care-delivery-form-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-care-delivery-form-hl7v2"
      },
      "name" : "48 診療提供形態：v2 Visit user code",
      "description" : "説明自由文：訪問・移動・電話等のVisit User Codeを選定。オンライン診療の全分類ではない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0130\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0130 ( Visit user code)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0130/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：訪問・移動・電話等のVisit User Codeを選定。オンライン診療の全分類ではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-ambulance-hl7yn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-ambulance-hl7yn"
      },
      "name" : "49 救急搬送有無：v2 Y/N Indicator",
      "description" : "説明自由文：救急搬送の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0136\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0136 ( Y/N Indicator)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0136/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：救急搬送の有無。 値域はHL7表0136のY/N。未確認や不明をNに変換しない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-inpatient-outpatient-jmix.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-inpatient-outpatient-jmix"
      },
      "name" : "50 入外区分：J-MIX 入外区分表",
      "description" : "説明自由文：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：第1版（2000年）\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www2.medis.or.jp/master/jmix/file/dset_t2.csv\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：旧版の公開標準。現行システムで採用する際の互換性を確認。FHIR公式canonicalは当該表で未定義。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-patient-class-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-patient-class-hl7v2"
      },
      "name" : "50 入外区分：v2 PATIENT CLASS",
      "description" : "説明自由文：v2 PATIENT CLASS\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0004\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0004 ( PATIENT CLASS)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0004/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-admission-discharge-event-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-admission-discharge-event-hl7v2"
      },
      "name" : "51 入退院区分：v2 EVENT TYPE CODE",
      "description" : "説明自由文：入退院の区分をADTイベントとして表現。イベントは永続的な患者状態と異なる。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0003\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0003 ( EVENT TYPE CODE)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0003/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：入退院の区分をADTイベントとして表現。イベントは永続的な患者状態と異なる。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-admission-discharge-event-hl7v2-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-admission-discharge-event-hl7v2-1"
      },
      "name" : "51 入院・退院・取消のADTイベント",
      "description" : "https://hl7.org/fhir/R4/v2/0003/index.html\n本成果物の業務用途別抽出案。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-admit-source-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-admit-source-fhir"
      },
      "name" : "52 入院経路：Admit source",
      "description" : "説明自由文：Admit source\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/admit-source\n\n出典の版・時点：4.0.1\n\n収載範囲：This value set defines a set of codes that can be used to indicate from where the patient came in.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-admit-source.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-admit-route-dpc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-admit-route-dpc"
      },
      "name" : "52 入院経路：DPC 入院経路",
      "description" : "説明自由文：DPC 入院経路\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-adt-movement-leave-event-hl7v2-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-adt-movement-leave-event-hl7v2-1"
      },
      "name" : "53 入退院・病床移動・外泊のイベント",
      "description" : "https://hl7.org/fhir/R4/v2/0003/index.html\n本成果物の業務用途別抽出案。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-admission-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-admission-status-fhir"
      },
      "name" : "53 入院・病床移動・外泊・退院ステータス：EncounterStatus",
      "description" : "説明自由文：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。\n\nコード体系URI：http://hl7.org/fhir/encounter-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Current state of the encounter.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-encounter-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：在院中・外泊中（onleave）等のEncounter状態。病床移動イベントは別ブック。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-adt-movement-leave-event-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-adt-movement-leave-event-hl7v2"
      },
      "name" : "53 入院・病床移動・外泊・退院ステータス：v2 EVENT TYPE CODE",
      "description" : "説明自由文：入院・転棟・外泊・退院をADTイベントとして表現。イベントとステータスは別属性として管理。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0003\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0003 ( EVENT TYPE CODE)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0003/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：入院・転棟・外泊・退院をADTイベントとして表現。イベントとステータスは別属性として管理。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-bed-status-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-bed-status-hl7v2"
      },
      "name" : "54 病床空き状況：v2 BED STATUS",
      "description" : "説明自由文：v2 BED STATUS\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0116\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0116 ( BED STATUS)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0116/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-care-transition-destination-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-care-transition-destination-fhir"
      },
      "name" : "55 退院後の診療移行先区分：Discharge disposition",
      "description" : "説明自由文：退院後の継続診療・療養移行先区分。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/discharge-disposition\n\n出典の版・時点：1.0.1\n\n収載範囲：This value set defines a set of codes that can be used to where the patient left the hospital.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://terminology.hl7.org/CodeSystem-discharge-disposition.html\n配布元: https://terminology.hl7.org/package.tgz\n\n権利表示・利用条件：This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: https://terminology.hl7.org/license\n\n備考情報：退院後の継続診療・療養移行先区分。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-discharge-destination-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-discharge-destination-fhir"
      },
      "name" : "56 退院先区分：Discharge disposition",
      "description" : "説明自由文：Discharge disposition\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/discharge-disposition\n\n出典の版・時点：1.0.1\n\n収載範囲：This value set defines a set of codes that can be used to where the patient left the hospital.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://terminology.hl7.org/CodeSystem-discharge-disposition.html\n配布元: https://terminology.hl7.org/package.tgz\n\n権利表示・利用条件：This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: https://terminology.hl7.org/license\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-discharge-destination-dpc.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-discharge-destination-dpc"
      },
      "name" : "56 退院先区分：DPC 退院先",
      "description" : "説明自由文：DPC 退院先\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026年度・2026-03-25版\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.mhlw.go.jp/content/12400000/001679918.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-control-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-control-hl7v2"
      },
      "name" : "57 オーダ処理区分：v2 ORDER CONTROL",
      "description" : "説明自由文：v2 ORDER CONTROL\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0119\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0119 ( ORDER CONTROL)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0119/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-input-authorization-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-input-authorization-hl7v2"
      },
      "name" : "58 オーダ入力形態区分：v2 Authorization Mode",
      "description" : "説明自由文：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0483\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0483 ( Authorization Mode)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0483/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：ORC-30入力者承認モード。電子・口頭・電話等の入力承認形態。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-priority-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-priority-fhir"
      },
      "name" : "59 オーダ優先度：RequestPriority",
      "description" : "説明自由文：RequestPriority\n\nコード体系URI：http://hl7.org/fhir/request-priority\n\n出典の版・時点：4.0.1\n\n収載範囲：Identifies the level of importance to be assigned to actioning the request.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-priority.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-priority-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-priority-hl7v2"
      },
      "name" : "59 オーダ優先度：v2 PRIORITY (COMPONENT 6 QTY/TIMING[735])",
      "description" : "説明自由文：v2 PRIORITY (COMPONENT 6 QTY/TIMING[735])\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0027\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0027 ( PRIORITY (COMPONENT 6 QTY/TIMING[735]))\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0027/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-status-fhir"
      },
      "name" : "60 オーダステータス：RequestStatus",
      "description" : "説明自由文：RequestStatus\n\nコード体系URI：http://hl7.org/fhir/request-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Codes identifying the lifecycle stage of a request.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-request-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-order-status-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-order-status-hl7v2"
      },
      "name" : "60 オーダステータス：v2 ORDER STATUS",
      "description" : "説明自由文：v2 ORDER STATUS\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0038\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0038 ( ORDER STATUS)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0038/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-scheduling-filler-status-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-scheduling-filler-status-hl7v2"
      },
      "name" : "61 スケジューリング・事前準備状態：v2 Filler Status Codes",
      "description" : "説明自由文：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0278\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0278 ( Filler Status Codes)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0278/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：スケジューリングのFiller Status。検査ごとの食止め・前処置の状態は含まない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-lab-reception-task-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-lab-reception-task-status-fhir"
      },
      "name" : "62 検査受付状態：TaskStatus",
      "description" : "説明自由文：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。\n\nコード体系URI：http://hl7.org/fhir/task-status\n\n出典の版・時点：4.0.1\n\n収載範囲：The current status of the task.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-task-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：検査受付業務をTaskとして管理する場合の受付・受諾・却下・準備完了・実行状態。受領済みはreceived、受諾済みはaccepted。検体の品質状態は別属性。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-test-execution-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-test-execution-status-fhir"
      },
      "name" : "63 検査実施状態：EventStatus",
      "description" : "説明自由文：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。\n\nコード体系URI：http://hl7.org/fhir/event-status\n\n出典の版・時点：4.0.1\n\n収載範囲：Codes identifying the lifecycle stage of an event.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-event-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Procedure.status等で用いる実施状態。検査受付状態・結果確定状態とは区別。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-test-report-status-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-test-report-status-fhir"
      },
      "name" : "64 検査報告状態：DiagnosticReportStatus",
      "description" : "説明自由文：DiagnosticReportStatus\n\nコード体系URI：http://hl7.org/fhir/diagnostic-report-status\n\n出典の版・時点：4.0.1\n\n収載範囲：The status of the diagnostic report.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-diagnostic-report-status.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-test-report-status-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-test-report-status-hl7v2"
      },
      "name" : "64 検査報告状態：v2 RESULT STATUS - OBR",
      "description" : "説明自由文：v2 RESULT STATUS - OBR\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0123\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0123 ( RESULT STATUS - OBR)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0123/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-test-major-category-fhir.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-test-major-category-fhir"
      },
      "name" : "68 検査種別（大区分）：Observation Category Codes",
      "description" : "説明自由文：検査を含むObservation大分類。検体検査はlaboratory、画像はimaging。検査以外のカテゴリもベースには含む。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/observation-category\n\n出典の版・時点：4.0.1\n\n収載範囲：Observation Category codes.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/codesystem-observation-category.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：検査を含むObservation大分類。検体検査はlaboratory、画像はimaging。検査以外のカテゴリもベースには含む。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-test-minor-category-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-test-minor-category-hl7v2"
      },
      "name" : "69 検査種別（小区分）：v2 DIAGNOSTIC SERVICE SECTION ID",
      "description" : "説明自由文：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0074\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0074 ( DIAGNOSTIC SERVICE SECTION ID)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0074/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-lab-result-value-type-hl70125.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-lab-result-value-type-hl70125"
      },
      "name" : "70 検体検査結果値タイプ：HL7表0125 値型（SS-MIX2収載）",
      "description" : "説明自由文：OBX-2用。HL7の全データ型一覧とは異なる。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：SS-MIX2 Ver.1.2i\n\n収載範囲：出典の当該表全件\n\n引用ベースとなったマスタ出典名またはURL：https://www.jami.jp/wp-content/uploads/2024/05/SS-MIX2-標準化ストレージ-仕様書-Ver.1.2i_コード表.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：OBX-2用。HL7の全データ型一覧とは異なる。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-4.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-4"
      },
      "name" : "71 Body Length Units",
      "description" : "https://hl7.org/fhir/R4/valueset-ucum-bodylength.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-3.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-3"
      },
      "name" : "71 Body Temperature Units",
      "description" : "https://hl7.org/fhir/R4/valueset-ucum-bodytemp.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-7.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-7"
      },
      "name" : "71 Body Weight Units",
      "description" : "https://hl7.org/fhir/R4/valueset-ucum-bodyweight.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-6.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-6"
      },
      "name" : "71 Common UCUM Codes for Age",
      "description" : "https://hl7.org/fhir/R4/valueset-age-units.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-2.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-2"
      },
      "name" : "71 Common UCUM Codes for Distance",
      "description" : "https://hl7.org/fhir/R4/valueset-distance-units.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-5.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-5"
      },
      "name" : "71 Common UCUM Codes for Duration",
      "description" : "https://hl7.org/fhir/R4/valueset-duration-units.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-1"
      },
      "name" : "71 UnitsOfTime",
      "description" : "https://hl7.org/fhir/R4/valueset-units-of-time.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-lab-units-ucum-8.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-lab-units-ucum-8"
      },
      "name" : "71 Vital Signs Units",
      "description" : "https://hl7.org/fhir/R4/valueset-ucum-vitals-common.html\nHL7 FHIR R4公開ValueSetの全明示コード。JP配布表にない同一UCUM体系のコードは出典を付してベースに補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-lab-units-ucum.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-lab-units-ucum"
      },
      "name" : "71 検体検査結果単位：The Unified Code for Units of Measure (UCUM)",
      "description" : "説明自由文：JP配布のUCUM列挙表。UCUM文法で構成可能な単位式全体の網羅ではない。 公開FHIR ValueSetに含まれる不足コードを備考付きで補充。\n\nコード体系URI：http://unitsofmeasure.org\n\n出典の版・時点：3.0.3\n\n収載範囲：The Unified Code for Units of Measure (UCUM) is a code system intended to include all units of measures being contemporarily used in international science, engineering, and business. \ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright © 1999-2023 Regenstrief Institute, Inc. All rights reserved. https://ucum.org/\n\n備考情報：JP配布のUCUM列挙表。UCUM文法で構成可能な単位式全体の網羅ではない。 公開FHIR ValueSetに含まれる不足コードを備考付きで補充。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-lab-abnormal-flags.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-lab-abnormal-flags"
      },
      "name" : "72 検体検査結果異常値マーク：v3 Code System ObservationInterpretation",
      "description" : "説明自由文： 日本語名称はJP Terminologyのdisplay補助表による。原標準の表示名は保持。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation\n\n出典の版・時点：2018-08-12\n\n収載範囲：One or more codes providing a rough qualitative interpretation of the observation, such as \"normal\" / \"abnormal\", \"low\" / \"high\", \"better\" / \"worse\", \"resistant\" /  \"susceptible\", \"expected\" / \"not expected\". The value set is intended to be for ANY use where coded representation of an interpretation is needed.\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v3/ObservationInterpretation/cs.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n日本語名称: https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報： 日本語名称はJP Terminologyのdisplay補助表による。原標準の表示名は保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-infection-lab-jlac10.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-infection-lab-jlac10"
      },
      "name" : "73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC10感染症検査項目セット",
      "description" : "説明自由文：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。\n\nコード体系URI：http://jpfhir.jp/fhir/clins/CodeSystem/JLAC10/JP_CLINS_ObsLabResult_InfectionLabo_CS\n\n出典の版・時点：2026.11\n\n収載範囲：CLINS 電子カルテ共有サービス用 JLAC10感染症検査項目セット\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：（一社）日本医療情報学会. CC BY-ND 4.0\n\n備考情報：CLINS感染症セットの収載範囲。日本の感染症検査項目すべてを網羅するものではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-infection-lab-jlac11.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-infection-lab-jlac11"
      },
      "name" : "73 感染症検査項目：CLINS 電子カルテ共有サービス用:JLAC11感染症検査項目セット",
      "description" : "説明自由文：CLINS感染症セットの収載範囲。運用組織の公式コード表が配布された場合は公式版を優先。\n\nコード体系URI：http://jpfhir.jp/fhir/clins/CodeSystem/JLAC11/JP_CLINS_ObsLabResult_InfectionLabo_CS\n\n出典の版・時点：2026.11\n\n収載範囲：CLINS 電子カルテ共有サービス用 JLAC11感染症検査項目セット\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：（一社）日本医療情報学会. CC BY-ND 4.0\n\n備考情報：CLINS感染症セットの収載範囲。運用組織の公式コード表が配布された場合は公式版を優先。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-target-microorganism-jpcore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-target-microorganism-jpcore"
      },
      "name" : "74 目的菌種：JP Core Microbiology InfectiousAgent CodeSystem",
      "description" : "説明自由文：JP Core Microbiology InfectiousAgent CodeSystem\n\nコード体系URI：urn:oid:1.2.392.100495.10.3.100.5.27.6.1\n\n出典の版・時点：1.1.1\n\n収載範囲：微生物学的検査感染性物質コード  \n本コードは厚生労働省院内感染対策サーベイランス事業(https://janis.mhlw.go.jp/)で作成されているマスタを編集・加工して利用している\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n表示用概要: https://jpfhir.jp/fhir/core/terminology/igv-2.2611.0/\n\n権利表示・利用条件：Copyright FHIR Japanese implementation research working group in Japan Association of Medical Informatics (JAMI) 一般社団法人日本医療情報学会NeXEHRS課題研究会FHIR日本実装検討WG  \n厚生労働省院内感染対策サーベイランス事業(https://janis.mhlw.go.jp/)\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-modality-dicom-jpcore.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-modality-dicom-jpcore"
      },
      "name" : "87 モダリティ区分：JP Core Radiology Modality（DICOM）",
      "description" : "説明自由文：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。\n\nコード体系URI：http://dicom.nema.org/resources/ontology/DCM\n\n出典の版・時点：1.0.0\n\n収載範囲：JP Core Radiology Modality ValueSetの全明示コード\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-modality-hl7v2.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-modality-hl7v2"
      },
      "name" : "87 モダリティ区分：v2 Modality",
      "description" : "説明自由文：v2 Modality\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0259\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0259 ( Modality)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0259/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-specified-material-receipt.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-specified-material-receipt"
      },
      "name" : "89 特定器材：特定器材マスター（レセプト電算処理）",
      "description" : "説明自由文：取得時点の全件ファイル。金額や有効期間は更新される。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：2026-11-30取得\n\n収載範囲：ダウンロードした全レコード。\n\n引用ベースとなったマスタ出典名またはURL：https://shinryohoshu.mhlw.go.jp/shinryohoshu/downloadMenu/tFile\n仕様: https://shinryohoshu.mhlw.go.jp/shinryohoshu/file/spec/R08rec1.pdf\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：取得時点の全件ファイル。金額や有効期間は更新される。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "ValueSet"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "ValueSet-vs-implant-type-jmdn-1.html"
      }],
      "reference" : {
        "reference" : "ValueSet/vs-implant-type-jmdn-1"
      },
      "name" : "90 インプラント関連名称（抽出案）",
      "description" : "https://www.std.pmda.go.jp/scripts/stdDB/conf/stdDB_confjmdn.cgi\nhttps://www.std.pmda.go.jp/stdDB/Data/InfData/Infetc/JMDN.zip\n本成果物で作成した名称による抽出案。名称中の植込・埋込・インプラント・人工関節・人工骨・人工弁を抽出。公式インプラントValueSetではなく、適用漏れ・周辺機器混入の確認が必要。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-implant-type-jmdn.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-implant-type-jmdn"
      },
      "name" : "90 インプラント：医療機器一般的名称（JMDN）",
      "description" : "説明自由文：医療機器一般的名称の分類マスターをベースに選定。製品・ロット・UDIの一覧ではない。\n\nコード体系URI：当該公開表で識別。公式FHIR canonicalの定義なし。\n\n出典の版・時点：令和8年9月末確認（令和8年7月28日更新）\n\n収載範囲：2026年9月末確認版の一般的名称全件。\n\n引用ベースとなったマスタ出典名またはURL：https://www.std.pmda.go.jp/scripts/stdDB/conf/stdDB_confjmdn.cgi\nhttps://www.std.pmda.go.jp/stdDB/Data/InfData/Infetc/JMDN.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：医療機器一般的名称の分類マスターをベースに選定。製品・ロット・UDIの一覧ではない。",
      "exampleBoolean" : false
    },
    {
      "extension" : [{
        "url" : "http://hl7.org/fhir/tools/StructureDefinition/resource-information",
        "valueString" : "CodeSystem"
      },
      {
        "url" : "http://hl7.org/fhir/StructureDefinition/implementationguide-page",
        "valueUri" : "CodeSystem-cs-implant-site-snomed.html"
      }],
      "reference" : {
        "reference" : "CodeSystem/cs-implant-site-snomed"
      },
      "name" : "91 インプラント部位：インプラント部位の基礎解剖コード（DICOM CID 4）",
      "description" : "説明自由文：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。\n\nコード体系URI：http://snomed.info/sct\n\n出典の版・時点：DICOM 2025e\n\n収載範囲：CID4および参照CIDの明示コードを再帰展開し、同一体系・コードで重複排除。\n\n引用ベースとなったマスタ出典名またはURL：https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4030.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4031.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4040.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4042.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_3010.html\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。",
      "exampleBoolean" : false
    }],
    "page" : {
      "nameUrl" : "toc.html",
      "title" : "Table of Contents",
      "generation" : "html",
      "page" : [{
        "nameUrl" : "index.html",
        "title" : "COSMOS-H 共通領域 Terminology Draft Sample 概要",
        "generation" : "markdown"
      }]
    },
    "parameter" : [{
      "code" : "path-resource",
      "value" : "input/resources"
    },
    {
      "code" : "path-resource",
      "value" : "fsh-generated/resources"
    },
    {
      "code" : "path-pages",
      "value" : "input/pagecontent"
    },
    {
      "code" : "path-pages",
      "value" : "input/intro-notes"
    },
    {
      "code" : "path-pages",
      "value" : "fsh-generated/includes"
    },
    {
      "code" : "path-resource",
      "value" : "input/capabilities"
    },
    {
      "code" : "path-resource",
      "value" : "input/examples"
    },
    {
      "code" : "path-resource",
      "value" : "input/extensions"
    },
    {
      "code" : "path-resource",
      "value" : "input/models"
    },
    {
      "code" : "path-resource",
      "value" : "input/operations"
    },
    {
      "code" : "path-resource",
      "value" : "input/profiles"
    },
    {
      "code" : "path-resource",
      "value" : "input/vocabulary"
    },
    {
      "code" : "path-resource",
      "value" : "input/testing"
    },
    {
      "code" : "path-resource",
      "value" : "input/history"
    },
    {
      "code" : "path-pages",
      "value" : "template/config"
    },
    {
      "code" : "path-pages",
      "value" : "input/images"
    },
    {
      "code" : "path-tx-cache",
      "value" : "input-cache/txcache"
    }]
  }
}

```
