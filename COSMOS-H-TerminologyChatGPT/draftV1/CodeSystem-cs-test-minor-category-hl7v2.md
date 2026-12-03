# 69 検査種別（小区分）：v2 DIAGNOSTIC SERVICE SECTION ID - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **69 検査種別（小区分）：v2 DIAGNOSTIC SERVICE SECTION ID**

## CodeSystem: 69 検査種別（小区分）：v2 DIAGNOSTIC SERVICE SECTION ID (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-minor-category-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHTestMinorCategoryHl7v2CS |

 
説明自由文：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0074 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0074 ( DIAGNOSTIC SERVICE SECTION ID) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0074/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-test-minor-category-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-test-minor-category-hl7v2",
  "name" : "CosmosHTestMinorCategoryHl7v2CS",
  "title" : "69 検査種別（小区分）：v2 DIAGNOSTIC SERVICE SECTION ID",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0074\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0074 ( DIAGNOSTIC SERVICE SECTION ID)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0074/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：Diagnostic Service Section ID。大分類との親子関係はこの表だけでは定義されない。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 45,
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
    "code" : "AU",
    "display" : "Audiology"
  },
  {
    "code" : "BG",
    "display" : "Blood Gases"
  },
  {
    "code" : "BLB",
    "display" : "Blood Bank"
  },
  {
    "code" : "CG",
    "display" : "Cytogenetics"
  },
  {
    "code" : "CH",
    "display" : "Chemistry"
  },
  {
    "code" : "CP",
    "display" : "Cytopathology"
  },
  {
    "code" : "CT",
    "display" : "CAT Scan"
  },
  {
    "code" : "CTH",
    "display" : "Cardiac Catheterization"
  },
  {
    "code" : "CUS",
    "display" : "Cardiac Ultrasound"
  },
  {
    "code" : "EC",
    "display" : "Electrocardiac (e.g., EKG,  EEC, Holter)"
  },
  {
    "code" : "EN",
    "display" : "Electroneuro (EEG, EMG,EP,PSG)"
  },
  {
    "code" : "GE",
    "display" : "Genetics"
  },
  {
    "code" : "HM",
    "display" : "Hematology"
  },
  {
    "code" : "ICU",
    "display" : "Bedside ICU Monitoring"
  },
  {
    "code" : "IMG",
    "display" : "Diagnostic Imaging",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2000-11"
    }]
  },
  {
    "code" : "IMM",
    "display" : "Immunology"
  },
  {
    "code" : "LAB",
    "display" : "Laboratory"
  },
  {
    "code" : "MB",
    "display" : "Microbiology"
  },
  {
    "code" : "MCB",
    "display" : "Mycobacteriology"
  },
  {
    "code" : "MYC",
    "display" : "Mycology"
  },
  {
    "code" : "NMR",
    "display" : "Nuclear Magnetic Resonance"
  },
  {
    "code" : "NMS",
    "display" : "Nuclear Medicine Scan"
  },
  {
    "code" : "NRS",
    "display" : "Nursing Service Measures"
  },
  {
    "code" : "OSL",
    "display" : "Outside Lab"
  },
  {
    "code" : "OT",
    "display" : "Occupational Therapy"
  },
  {
    "code" : "OTH",
    "display" : "Other"
  },
  {
    "code" : "OUS",
    "display" : "OB Ultrasound"
  },
  {
    "code" : "PAR",
    "display" : "Parasitology",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2000-11"
    }]
  },
  {
    "code" : "PAT",
    "display" : "Pathology (gross & histopath, not surgical)",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2000-11"
    }]
  },
  {
    "code" : "PF",
    "display" : "Pulmonary Function"
  },
  {
    "code" : "PHR",
    "display" : "Pharmacy"
  },
  {
    "code" : "PHY",
    "display" : "Physician (Hx. Dx, admission note, etc.)"
  },
  {
    "code" : "PT",
    "display" : "Physical Therapy"
  },
  {
    "code" : "RAD",
    "display" : "Radiology"
  },
  {
    "code" : "RC",
    "display" : "Respiratory Care (therapy)"
  },
  {
    "code" : "RT",
    "display" : "Radiation Therapy"
  },
  {
    "code" : "RUS",
    "display" : "Radiology Ultrasound"
  },
  {
    "code" : "RX",
    "display" : "Radiograph"
  },
  {
    "code" : "SP",
    "display" : "Surgical Pathology"
  },
  {
    "code" : "SR",
    "display" : "Serology"
  },
  {
    "code" : "TX",
    "display" : "Toxicology"
  },
  {
    "code" : "URN",
    "display" : "Urinalysis",
    "property" : [{
      "code" : "source-7",
      "valueString" : "deprecated"
    },
    {
      "code" : "source-8",
      "valueString" : "2000-11"
    }]
  },
  {
    "code" : "VR",
    "display" : "Virology"
  },
  {
    "code" : "VUS",
    "display" : "Vascular Ultrasound"
  },
  {
    "code" : "XRC",
    "display" : "Cineradiograph"
  }]
}

```
