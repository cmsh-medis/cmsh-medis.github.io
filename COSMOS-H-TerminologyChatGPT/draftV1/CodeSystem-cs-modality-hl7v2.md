# 87 モダリティ区分：v2 Modality - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **87 モダリティ区分：v2 Modality**

## CodeSystem: 87 モダリティ区分：v2 Modality (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-modality-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHModalityHl7v2CS |

 
説明自由文：v2 Modality 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0259 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0259 ( Modality) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0259/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-modality-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-modality-hl7v2",
  "name" : "CosmosHModalityHl7v2CS",
  "title" : "87 モダリティ区分：v2 Modality",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 Modality\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0259\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0259 ( Modality)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0259/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 26,
  "property" : [{
    "code" : "source-7",
    "description" : "属性:status",
    "type" : "string"
  },
  {
    "code" : "source-8",
    "description" : "属性:deprecationDate",
    "type" : "string"
  }],
  "concept" : [{
    "code" : "AS",
    "display" : "Angioscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "BS",
    "display" : "Biomagnetic imaging",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "CD",
    "display" : "Color flow Doppler",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "CP",
    "display" : "Colposcopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "CR",
    "display" : "Computed radiography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "CS",
    "display" : "Cystoscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "CT",
    "display" : "Computed tomography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "DD",
    "display" : "Duplex Doppler",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "DG",
    "display" : "Diapanography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "DM",
    "display" : "Digital microscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "EC",
    "display" : "Echocardiography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "ES",
    "display" : "Endoscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "FA",
    "display" : "Fluorescein angiography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "FS",
    "display" : "Fundoscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "LP",
    "display" : "Laparoscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "LS",
    "display" : "Laser surface scan",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "MA",
    "display" : "Magnetic resonance angiography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "MS",
    "display" : "Magnetic resonance spectroscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "NM",
    "display" : "Nuclear Medicine (radioisotope study)",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "OT",
    "display" : "Other",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "PT",
    "display" : "Positron emission tomography (PET)",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "RF",
    "display" : "Radio fluoroscopy",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "ST",
    "display" : "Single photon emission computed tomography (SPECT)",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "TG",
    "display" : "Thermography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "US",
    "display" : "Ultrasound",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  },
  {
    "code" : "XA",
    "display" : "X-ray Angiography",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2015-09"
    }]
  }]
}

```
