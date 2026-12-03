# 87 モダリティ区分：JP Core Radiology Modality（DICOM） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **87 モダリティ区分：JP Core Radiology Modality（DICOM）**

## CodeSystem: 87 モダリティ区分：JP Core Radiology Modality（DICOM） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-modality-dicom-jpcore | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHModalityDicomJpcoreCS |

 
説明自由文：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。 
コード体系URI：http://dicom.nema.org/resources/ontology/DCM 
出典の版・時点：1.0.0 
収載範囲：JP Core Radiology Modality ValueSetの全明示コード 
引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-modality-dicom-jpcore",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-modality-dicom-jpcore",
  "name" : "CosmosHModalityDicomJpcoreCS",
  "title" : "87 モダリティ区分：JP Core Radiology Modality（DICOM）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。\n\nコード体系URI：http://dicom.nema.org/resources/ontology/DCM\n\n出典の版・時点：1.0.0\n\n収載範囲：JP Core Radiology Modality ValueSetの全明示コード\n\n引用ベースとなったマスタ出典名またはURL：https://jpfhir.jp/fhir/core/terminology/jpfhir-terminology.r4-2.2611.0.tgz\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DICOM全コードではなく、JP Core ValueSetが明示列挙するモダリティの全件。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 54,
  "concept" : [{
    "code" : "AR",
    "display" : "Autorefraction"
  },
  {
    "code" : "AU",
    "display" : "Basic Voice Audio"
  },
  {
    "code" : "BDUS",
    "display" : "Ultrasound Bone Densitometry"
  },
  {
    "code" : "BI",
    "display" : "Biomagnetic Imaging"
  },
  {
    "code" : "BMD",
    "display" : "Bone Mineral Densitometry"
  },
  {
    "code" : "CR",
    "display" : "Computed Radiography"
  },
  {
    "code" : "CT",
    "display" : "Computed Tomography"
  },
  {
    "code" : "DG",
    "display" : "Diaphanography"
  },
  {
    "code" : "DX",
    "display" : "Digital Radiography"
  },
  {
    "code" : "ECG",
    "display" : "Electrocardiography"
  },
  {
    "code" : "EPS",
    "display" : "Cardiac Electrophysiology"
  },
  {
    "code" : "ES",
    "display" : "Endoscopy"
  },
  {
    "code" : "GM",
    "display" : "General Microscopy"
  },
  {
    "code" : "HC",
    "display" : "Hard Copy"
  },
  {
    "code" : "HD",
    "display" : "Hemodynamic Waveform"
  },
  {
    "code" : "IO",
    "display" : "Intra-oral Radiography"
  },
  {
    "code" : "IVOCT",
    "display" : "Intravascular Optical Coherence Tomography"
  },
  {
    "code" : "IVUS",
    "display" : "Intravascular Ultrasound"
  },
  {
    "code" : "KER",
    "display" : "Keratometry"
  },
  {
    "code" : "KO",
    "display" : "Key Object Selection"
  },
  {
    "code" : "LEN",
    "display" : "Lensometry"
  },
  {
    "code" : "LS",
    "display" : "Laser Scan"
  },
  {
    "code" : "MG",
    "display" : "Mammography"
  },
  {
    "code" : "MR",
    "display" : "Magnetic Resonance"
  },
  {
    "code" : "NM",
    "display" : "Nuclear Medicine"
  },
  {
    "code" : "OAM",
    "display" : "Ophthalmic Axial Measurements"
  },
  {
    "code" : "OCT",
    "display" : "Optical Coherence Tomography"
  },
  {
    "code" : "OP",
    "display" : "Ophthalmic Photography"
  },
  {
    "code" : "OPM",
    "display" : "Ophthalmic Mapping"
  },
  {
    "code" : "OPT",
    "display" : "Ophthalmic Tomography"
  },
  {
    "code" : "OPV",
    "display" : "Ophthalmic Visual Field"
  },
  {
    "code" : "OSS",
    "display" : "Optical Surface Scanner"
  },
  {
    "code" : "OT",
    "display" : "Other"
  },
  {
    "code" : "PR",
    "display" : "Presentation State"
  },
  {
    "code" : "PT",
    "display" : "Positron emission tomography"
  },
  {
    "code" : "PX",
    "display" : "Panoramic X-Ray"
  },
  {
    "code" : "REG",
    "display" : "Registration"
  },
  {
    "code" : "RF",
    "display" : "Radiofluoroscopy"
  },
  {
    "code" : "RG",
    "display" : "Radiographic imaging"
  },
  {
    "code" : "RTDOSE",
    "display" : "RT Dose"
  },
  {
    "code" : "RTIMAGE",
    "display" : "RT Image"
  },
  {
    "code" : "RTPLAN",
    "display" : "RT Plan"
  },
  {
    "code" : "RTRECORD",
    "display" : "RT Treatment Record"
  },
  {
    "code" : "RTSTRUCT",
    "display" : "RT Structure Set"
  },
  {
    "code" : "SEG",
    "display" : "Segmentation"
  },
  {
    "code" : "SM",
    "display" : "Slide Microscopy"
  },
  {
    "code" : "SMR",
    "display" : "Stereometric Relationship"
  },
  {
    "code" : "SR",
    "display" : "Structured Report Document"
  },
  {
    "code" : "SRF",
    "display" : "Subjective Refraction"
  },
  {
    "code" : "TG",
    "display" : "Thermography"
  },
  {
    "code" : "US",
    "display" : "Ultrasound"
  },
  {
    "code" : "VA",
    "display" : "Visual Acuity"
  },
  {
    "code" : "XA",
    "display" : "X-Ray Angiography"
  },
  {
    "code" : "XC",
    "display" : "External-camera Photography"
  }]
}

```
