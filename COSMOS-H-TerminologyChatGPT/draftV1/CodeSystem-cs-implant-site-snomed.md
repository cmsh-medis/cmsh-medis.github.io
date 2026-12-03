# 91 インプラント部位：インプラント部位の基礎解剖コード（DICOM CID 4） - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **91 インプラント部位：インプラント部位の基礎解剖コード（DICOM CID 4）**

## CodeSystem: 91 インプラント部位：インプラント部位の基礎解剖コード（DICOM CID 4） (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-implant-site-snomed | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHImplantSiteSnomedCS |

 
説明自由文：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。 
コード体系URI：http://snomed.info/sct 
出典の版・時点：DICOM 2025e 
収載範囲：CID4および参照CIDの明示コードを再帰展開し、同一体系・コードで重複排除。 
引用ベースとなったマスタ出典名またはURL：https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4.html https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4030.html https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4031.html https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4040.html https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4042.html https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_3010.html 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-implant-site-snomed",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-implant-site-snomed",
  "name" : "CosmosHImplantSiteSnomedCS",
  "title" : "91 インプラント部位：インプラント部位の基礎解剖コード（DICOM CID 4）",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。\n\nコード体系URI：http://snomed.info/sct\n\n出典の版・時点：DICOM 2025e\n\n収載範囲：CID4および参照CIDの明示コードを再帰展開し、同一体系・コードで重複排除。\n\n引用ベースとなったマスタ出典名またはURL：https://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4030.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4031.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4040.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_4042.html\nhttps://dicom.nema.org/medical/dicom/2025e/output/chtml/part16/sect_CID_3010.html\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：DICOM解剖学的部位を基礎コードに選定。インプラント製品別の許容部位セットではない。SNOMED CT内容を含む場合は同利用条件に従う。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 348,
  "concept" : [{
    "code" : "818981001",
    "display" : "Abdomen"
  },
  {
    "code" : "818982008",
    "display" : "Abdomen and Pelvis"
  },
  {
    "code" : "85856004",
    "display" : "Acromioclavicular joint"
  },
  {
    "code" : "70258002",
    "display" : "Ankle joint"
  },
  {
    "code" : "53505006",
    "display" : "Anus"
  },
  {
    "code" : "86598002",
    "display" : "Apex of Lung"
  },
  {
    "code" : "28273000",
    "display" : "Bile duct"
  },
  {
    "code" : "34707002",
    "display" : "Biliary tract"
  },
  {
    "code" : "89837001",
    "display" : "Bladder"
  },
  {
    "code" : "72001000",
    "display" : "Bone of lower limb"
  },
  {
    "code" : "371195002",
    "display" : "Bone of upper limb"
  },
  {
    "code" : "76752008",
    "display" : "Breast"
  },
  {
    "code" : "955009",
    "display" : "Bronchus"
  },
  {
    "code" : "80144004",
    "display" : "Calcaneus"
  },
  {
    "code" : "113257007",
    "display" : "Cardiovascular system"
  },
  {
    "code" : "122494005",
    "display" : "Cervical spine"
  },
  {
    "code" : "1217257000",
    "display" : "Cervico-thoracic spine"
  },
  {
    "code" : "816094009",
    "display" : "Chest"
  },
  {
    "code" : "416775004",
    "display" : "Chest, Abdomen and Pelvis"
  },
  {
    "code" : "416550000",
    "display" : "Chest and Abdomen"
  },
  {
    "code" : "51299004",
    "display" : "Clavicle"
  },
  {
    "code" : "64688005",
    "display" : "Coccyx"
  },
  {
    "code" : "71854001",
    "display" : "Colon"
  },
  {
    "code" : "79741001",
    "display" : "Common bile duct"
  },
  {
    "code" : "38848004",
    "display" : "Duodenum"
  },
  {
    "code" : "16953009",
    "display" : "Elbow joint"
  },
  {
    "code" : "38266002",
    "display" : "Entire body"
  },
  {
    "code" : "32849002",
    "display" : "Intra-esophageal"
  },
  {
    "code" : "110861005",
    "display" : "Esophagus, stomach and duodenum"
  },
  {
    "code" : "66019005",
    "display" : "Extremity"
  },
  {
    "code" : "81745001",
    "display" : "Eye"
  },
  {
    "code" : "371398005",
    "display" : "Eye region"
  },
  {
    "code" : "91397008",
    "display" : "Facial bones"
  },
  {
    "code" : "71341001",
    "display" : "Femur"
  },
  {
    "code" : "87342007",
    "display" : "Fibula"
  },
  {
    "code" : "7569003",
    "display" : "Finger"
  },
  {
    "code" : "56459004",
    "display" : "Foot"
  },
  {
    "code" : "14975008",
    "display" : "Forearm"
  },
  {
    "code" : "28231008",
    "display" : "Gallbladder"
  },
  {
    "code" : "85562004",
    "display" : "Hand"
  },
  {
    "code" : "69536005",
    "display" : "Head"
  },
  {
    "code" : "774007",
    "display" : "Head and Neck"
  },
  {
    "code" : "80891009",
    "display" : "Endo-cardiac"
  },
  {
    "code" : "29836001",
    "display" : "Hip"
  },
  {
    "code" : "24136001",
    "display" : "Hip joint"
  },
  {
    "code" : "85050009",
    "display" : "Humerus"
  },
  {
    "code" : "34516001",
    "display" : "Ileum"
  },
  {
    "code" : "22356005",
    "display" : "Ilium"
  },
  {
    "code" : "361078006",
    "display" : "Internal Auditory Canal"
  },
  {
    "code" : "661005",
    "display" : "Jaw region"
  },
  {
    "code" : "21306003",
    "display" : "Jejunum"
  },
  {
    "code" : "72696002",
    "display" : "Knee"
  },
  {
    "code" : "14742008",
    "display" : "Large intestine"
  },
  {
    "code" : "4596009",
    "display" : "Larynx"
  },
  {
    "code" : "303270005",
    "display" : "Liver and biliary structure"
  },
  {
    "code" : "30021000",
    "display" : "Lower leg"
  },
  {
    "code" : "61685007",
    "display" : "Lower limb"
  },
  {
    "code" : "63337009",
    "display" : "Lower trunk"
  },
  {
    "code" : "122496007",
    "display" : "Lumbar spine"
  },
  {
    "code" : "1217253001",
    "display" : "Lumbo-sacral spine"
  },
  {
    "code" : "91609006",
    "display" : "Mandible"
  },
  {
    "code" : "59066005",
    "display" : "Mastoid bone"
  },
  {
    "code" : "70925003",
    "display" : "Maxilla"
  },
  {
    "code" : "72410000",
    "display" : "Mediastinum"
  },
  {
    "code" : "102292000",
    "display" : "Muscle of lower limb"
  },
  {
    "code" : "30608006",
    "display" : "Muscle of upper limb"
  },
  {
    "code" : "74386004",
    "display" : "Nasal bone"
  },
  {
    "code" : "45048000",
    "display" : "Neck"
  },
  {
    "code" : "416319003",
    "display" : "Neck, Chest, Abdomen and Pelvis"
  },
  {
    "code" : "416152001",
    "display" : "Neck, Chest and Abdomen"
  },
  {
    "code" : "417437006",
    "display" : "Neck and Chest"
  },
  {
    "code" : "55024004",
    "display" : "Optic canal"
  },
  {
    "code" : "363654007",
    "display" : "Orbital structure"
  },
  {
    "code" : "15776009",
    "display" : "Pancreas"
  },
  {
    "code" : "69930009",
    "display" : "Pancreatic duct"
  },
  {
    "code" : "110621006",
    "display" : "Pancreatic duct and bile duct systems"
  },
  {
    "code" : "2095001",
    "display" : "Paranasal sinus"
  },
  {
    "code" : "45289007",
    "display" : "Parotid gland"
  },
  {
    "code" : "64234005",
    "display" : "Patella"
  },
  {
    "code" : "816092008",
    "display" : "Pelvis"
  },
  {
    "code" : "1231522001",
    "display" : "Pelvis and lower extremities"
  },
  {
    "code" : "706342009",
    "display" : "Phantom"
  },
  {
    "code" : "41216001",
    "display" : "Prostate"
  },
  {
    "code" : "34402009",
    "display" : "Endo-rectal"
  },
  {
    "code" : "113197003",
    "display" : "Rib"
  },
  {
    "code" : "1217254007",
    "display" : "Sacro-coccygeal Spine"
  },
  {
    "code" : "39723000",
    "display" : "Sacroiliac joint"
  },
  {
    "code" : "54735007",
    "display" : "Sacrum"
  },
  {
    "code" : "79601000",
    "display" : "Scapula"
  },
  {
    "code" : "42575006",
    "display" : "Sella turcica"
  },
  {
    "code" : "58742003",
    "display" : "Sesamoid bones of foot"
  },
  {
    "code" : "16982005",
    "display" : "Shoulder"
  },
  {
    "code" : "89546000",
    "display" : "Skull"
  },
  {
    "code" : "30315005",
    "display" : "Small intestine"
  },
  {
    "code" : "421060004",
    "display" : "Spine"
  },
  {
    "code" : "737561001",
    "display" : "Spine and/or cord"
  },
  {
    "code" : "7844006",
    "display" : "Sternoclavicular joint"
  },
  {
    "code" : "56873002",
    "display" : "Sternum"
  },
  {
    "code" : "69695003",
    "display" : "Stomach"
  },
  {
    "code" : "54019009",
    "display" : "Submandibular gland"
  },
  {
    "code" : "27949001",
    "display" : "Tarsal joint"
  },
  {
    "code" : "53620006",
    "display" : "Temporomandibular joint"
  },
  {
    "code" : "68367000",
    "display" : "Thigh"
  },
  {
    "code" : "122495006",
    "display" : "Thoracic spine"
  },
  {
    "code" : "1217256009",
    "display" : "Thoraco-lumbar spine"
  },
  {
    "code" : "76505004",
    "display" : "Thumb"
  },
  {
    "code" : "29707007",
    "display" : "Toe"
  },
  {
    "code" : "44567001",
    "display" : "Trachea"
  },
  {
    "code" : "22943007",
    "display" : "Trunk"
  },
  {
    "code" : "40983000",
    "display" : "Upper arm"
  },
  {
    "code" : "53120007",
    "display" : "Upper limb"
  },
  {
    "code" : "67734004",
    "display" : "Upper trunk"
  },
  {
    "code" : "431491007",
    "display" : "Upper urinary tract"
  },
  {
    "code" : "87953007",
    "display" : "Endo-ureteric"
  },
  {
    "code" : "13648007",
    "display" : "Endo-urethral"
  },
  {
    "code" : "110639002",
    "display" : "Uterus and fallopian tubes"
  },
  {
    "code" : "110517009",
    "display" : "Vertebral column and cranium"
  },
  {
    "code" : "74670003",
    "display" : "Wrist joint"
  },
  {
    "code" : "13881006",
    "display" : "Zygoma"
  },
  {
    "code" : "7832008",
    "display" : "Abdominal aorta"
  },
  {
    "code" : "23451007",
    "display" : "Adrenal gland"
  },
  {
    "code" : "57034009",
    "display" : "Aortic arch"
  },
  {
    "code" : "12738006",
    "display" : "Brain"
  },
  {
    "code" : "69105007",
    "display" : "Carotid Artery"
  },
  {
    "code" : "113305005",
    "display" : "Cerebellum"
  },
  {
    "code" : "11279006",
    "display" : "Circle of Willis"
  },
  {
    "code" : "41801008",
    "display" : "Coronary artery"
  },
  {
    "code" : "128320002",
    "display" : "Cranial venous system"
  },
  {
    "code" : "299716001",
    "display" : "Iliac and/or femoral artery"
  },
  {
    "code" : "64033007",
    "display" : "Endo-renal"
  },
  {
    "code" : "10200004",
    "display" : "Liver"
  },
  {
    "code" : "111002",
    "display" : "Parathyroid"
  },
  {
    "code" : "81040000",
    "display" : "Pulmonary artery"
  },
  {
    "code" : "2841007",
    "display" : "Renal artery"
  },
  {
    "code" : "78961009",
    "display" : "Spleen"
  },
  {
    "code" : "40689003",
    "display" : "Testis"
  },
  {
    "code" : "113262008",
    "display" : "Thoracic aorta"
  },
  {
    "code" : "9875009",
    "display" : "Thymus"
  },
  {
    "code" : "69748006",
    "display" : "Thyroid"
  },
  {
    "code" : "35039007",
    "display" : "Uterus"
  },
  {
    "code" : "110612005",
    "display" : "Anus, rectum and sigmoid colon"
  },
  {
    "code" : "110837003",
    "display" : "Bladder and urethra"
  },
  {
    "code" : "71252005",
    "display" : "Cervix"
  },
  {
    "code" : "84301002",
    "display" : "External auditory canal"
  },
  {
    "code" : "26893007",
    "display" : "Inguinal region"
  },
  {
    "code" : "818987002",
    "display" : "Intra-abdominopelvic"
  },
  {
    "code" : "816989007",
    "display" : "Intra-pelvic"
  },
  {
    "code" : "43799004",
    "display" : "Intra-thoracic"
  },
  {
    "code" : "39352004",
    "display" : "Joint"
  },
  {
    "code" : "91747007",
    "display" : "Lumen of blood vessel"
  },
  {
    "code" : "360955006",
    "display" : "Nasopharynx"
  },
  {
    "code" : "54066008",
    "display" : "Pharynx"
  },
  {
    "code" : "312535008",
    "display" : "Pharynx and larynx"
  },
  {
    "code" : "60184004",
    "display" : "Sigmoid colon"
  },
  {
    "code" : "110726009",
    "display" : "Trachea and bronchus"
  },
  {
    "code" : "128585006",
    "display" : "Anomalous pulmonary vein"
  },
  {
    "code" : "128553008",
    "display" : "Antecubital vein"
  },
  {
    "code" : "194996006",
    "display" : "Anterior cardiac vein"
  },
  {
    "code" : "8012006",
    "display" : "Anterior communicating artery"
  },
  {
    "code" : "17388009",
    "display" : "Anterior spinal artery"
  },
  {
    "code" : "68053000",
    "display" : "Anterior tibial artery"
  },
  {
    "code" : "15825003",
    "display" : "Aorta"
  },
  {
    "code" : "128551005",
    "display" : "Aortic fistula"
  },
  {
    "code" : "128564006",
    "display" : "Apex of left ventricle"
  },
  {
    "code" : "128565007",
    "display" : "Apex of right ventricle"
  },
  {
    "code" : "51114001",
    "display" : "Endo-arterial"
  },
  {
    "code" : "54247002",
    "display" : "Ascending aorta"
  },
  {
    "code" : "67937003",
    "display" : "Axillary Artery"
  },
  {
    "code" : "68705008",
    "display" : "Axillary vein"
  },
  {
    "code" : "72107004",
    "display" : "Azygos vein"
  },
  {
    "code" : "128981007",
    "display" : "Baffle"
  },
  {
    "code" : "59011009",
    "display" : "Basilar artery"
  },
  {
    "code" : "91830000",
    "display" : "Body conduit"
  },
  {
    "code" : "128548003",
    "display" : "Boyd's perforating vein"
  },
  {
    "code" : "17137000",
    "display" : "Brachial artery"
  },
  {
    "code" : "20115005",
    "display" : "Brachial vein"
  },
  {
    "code" : "20699002",
    "display" : "Cephalic vein"
  },
  {
    "code" : "88556005",
    "display" : "Cerebral artery"
  },
  {
    "code" : "253276007",
    "display" : "Common atrium"
  },
  {
    "code" : "32062004",
    "display" : "Common carotid artery"
  },
  {
    "code" : "181347005",
    "display" : "Common Femoral Artery"
  },
  {
    "code" : "73634005",
    "display" : "Common iliac artery"
  },
  {
    "code" : "46027005",
    "display" : "Common iliac vein"
  },
  {
    "code" : "45503006",
    "display" : "Common ventricle"
  },
  {
    "code" : "128555001",
    "display" : "Congenital coronary artery fistula to left atrium"
  },
  {
    "code" : "128556000",
    "display" : "Congenital coronary artery fistula to left ventricle"
  },
  {
    "code" : "128557009",
    "display" : "Congenital coronary artery fistula to right atrium"
  },
  {
    "code" : "128558004",
    "display" : "Congenital coronary artery fistula to right ventricle"
  },
  {
    "code" : "111289009",
    "display" : "Pulmonary arteriovenous fistula"
  },
  {
    "code" : "90219004",
    "display" : "Coronary sinus"
  },
  {
    "code" : "32672002",
    "display" : "Descending thoracic aorta"
  },
  {
    "code" : "128554002",
    "display" : "Dodd's perforating vein"
  },
  {
    "code" : "22286001",
    "display" : "External carotid artery"
  },
  {
    "code" : "113269004",
    "display" : "External iliac artery"
  },
  {
    "code" : "63507001",
    "display" : "External iliac vein"
  },
  {
    "code" : "23074001",
    "display" : "Facial artery"
  },
  {
    "code" : "7657000",
    "display" : "Femoral artery"
  },
  {
    "code" : "83419000",
    "display" : "Femoral vein"
  },
  {
    "code" : "110568007",
    "display" : "Gastric vein"
  },
  {
    "code" : "128559007",
    "display" : "Genicular artery"
  },
  {
    "code" : "5928000",
    "display" : "Great cardiac vein"
  },
  {
    "code" : "60734001",
    "display" : "Great saphenous vein"
  },
  {
    "code" : "76015000",
    "display" : "Hepatic artery"
  },
  {
    "code" : "8993003",
    "display" : "Hepatic vein"
  },
  {
    "code" : "128560002",
    "display" : "Hunterian perforating vein"
  },
  {
    "code" : "10293006",
    "display" : "Iliac artery"
  },
  {
    "code" : "244411005",
    "display" : "Iliac vein"
  },
  {
    "code" : "195416006",
    "display" : "Inferior cardiac vein"
  },
  {
    "code" : "51249003",
    "display" : "Inferior left pulmonary vein"
  },
  {
    "code" : "33795007",
    "display" : "Inferior mesenteric artery"
  },
  {
    "code" : "113273001",
    "display" : "Inferior right pulmonary vein"
  },
  {
    "code" : "64131007",
    "display" : "Inferior vena cava"
  },
  {
    "code" : "12691009",
    "display" : "Innominate artery"
  },
  {
    "code" : "8887007",
    "display" : "Innominate vein"
  },
  {
    "code" : "86117002",
    "display" : "Internal carotid artery"
  },
  {
    "code" : "12123001",
    "display" : "Internal jugular vein"
  },
  {
    "code" : "90024005",
    "display" : "Internal iliac artery"
  },
  {
    "code" : "69327007",
    "display" : "Internal mammary artery"
  },
  {
    "code" : "128563000",
    "display" : "Juxtaposed atrial appendage"
  },
  {
    "code" : "59749000",
    "display" : "Lacrimal artery"
  },
  {
    "code" : "128979005",
    "display" : "Lacrimal artery of right eye"
  },
  {
    "code" : "82471001",
    "display" : "Left atrium"
  },
  {
    "code" : "33626005",
    "display" : "Left auricular appendage"
  },
  {
    "code" : "113270003",
    "display" : "Left femoral artery"
  },
  {
    "code" : "50408007",
    "display" : "Left pulmonary artery"
  },
  {
    "code" : "87878005",
    "display" : "Left ventricle"
  },
  {
    "code" : "70238003",
    "display" : "Left ventricle inflow tract"
  },
  {
    "code" : "13418002",
    "display" : "Left ventricle outflow tract"
  },
  {
    "code" : "113264009",
    "display" : "Lingual artery"
  },
  {
    "code" : "34635009",
    "display" : "Lumbar artery"
  },
  {
    "code" : "86570000",
    "display" : "Mesenteric artery"
  },
  {
    "code" : "128583004",
    "display" : "Mesenteric vein"
  },
  {
    "code" : "31145008",
    "display" : "Occipital artery"
  },
  {
    "code" : "32114007",
    "display" : "Occipital vein"
  },
  {
    "code" : "53549008",
    "display" : "Ophthalmic artery"
  },
  {
    "code" : "83330001",
    "display" : "Patent ductus arteriosus"
  },
  {
    "code" : "8821006",
    "display" : "Peroneal artery"
  },
  {
    "code" : "43899006",
    "display" : "Popliteal artery"
  },
  {
    "code" : "32764006",
    "display" : "Portal vein"
  },
  {
    "code" : "43119007",
    "display" : "Posterior communication artery"
  },
  {
    "code" : "128569001",
    "display" : "Posterior medial tributary"
  },
  {
    "code" : "13363002",
    "display" : "Posterior tibial artery"
  },
  {
    "code" : "14944004",
    "display" : "Primitive aorta"
  },
  {
    "code" : "91707000",
    "display" : "Primitive pulmonary artery"
  },
  {
    "code" : "31677005",
    "display" : "Profunda Femoris Artery"
  },
  {
    "code" : "128584005",
    "display" : "Pulmonary artery conduit"
  },
  {
    "code" : "128586007",
    "display" : "Pulmonary chamber of cor triatriatum"
  },
  {
    "code" : "122972007",
    "display" : "Pulmonary vein"
  },
  {
    "code" : "128566008",
    "display" : "Pulmonary vein confluence"
  },
  {
    "code" : "128567004",
    "display" : "Pulmonary venous atrium"
  },
  {
    "code" : "45631007",
    "display" : "Radial artery"
  },
  {
    "code" : "56400007",
    "display" : "Renal vein"
  },
  {
    "code" : "73829009",
    "display" : "Right atrium"
  },
  {
    "code" : "68300000",
    "display" : "Right auricular appendage"
  },
  {
    "code" : "69833005",
    "display" : "Right femoral artery"
  },
  {
    "code" : "78480002",
    "display" : "Right pulmonary artery"
  },
  {
    "code" : "53085002",
    "display" : "Right ventricle"
  },
  {
    "code" : "8017000",
    "display" : "Right ventricle inflow"
  },
  {
    "code" : "44627009",
    "display" : "Right ventricle outflow tract"
  },
  {
    "code" : "128587003",
    "display" : "Saphenofemoral junction"
  },
  {
    "code" : "362072009",
    "display" : "Saphenous vein"
  },
  {
    "code" : "22083002",
    "display" : "Splenic artery"
  },
  {
    "code" : "35819009",
    "display" : "Splenic vein"
  },
  {
    "code" : "36765005",
    "display" : "Subclavian artery"
  },
  {
    "code" : "9454009",
    "display" : "Subclavian vein"
  },
  {
    "code" : "181349008",
    "display" : "Superficial Femoral Artery"
  },
  {
    "code" : "15672000",
    "display" : "Superficial temporal artery"
  },
  {
    "code" : "43863001",
    "display" : "Superior left pulmonary vein"
  },
  {
    "code" : "42258001",
    "display" : "Superior mesenteric artery"
  },
  {
    "code" : "8629005",
    "display" : "Superior right pulmonary vein"
  },
  {
    "code" : "72021004",
    "display" : "Superior thyroid artery"
  },
  {
    "code" : "48345005",
    "display" : "Superior vena cava"
  },
  {
    "code" : "128589000",
    "display" : "Systemic collateral artery to lung"
  },
  {
    "code" : "128568009",
    "display" : "Systemic venous atrium"
  },
  {
    "code" : "61959006",
    "display" : "Truncus arteriosus communis"
  },
  {
    "code" : "57850000",
    "display" : "Truncus coeliacus"
  },
  {
    "code" : "44984001",
    "display" : "Ulnar artery"
  },
  {
    "code" : "50536004",
    "display" : "Umbilical artery"
  },
  {
    "code" : "284639000",
    "display" : "Umbilical vein"
  },
  {
    "code" : "29092000",
    "display" : "Endo-venous"
  },
  {
    "code" : "35532006",
    "display" : "Vena cava"
  },
  {
    "code" : "34340008",
    "display" : "Venous network"
  },
  {
    "code" : "85234005",
    "display" : "Vertebral artery"
  },
  {
    "code" : "59652004",
    "display" : "Atrium"
  },
  {
    "code" : "91470000",
    "display" : "Axilla"
  },
  {
    "code" : "77568009",
    "display" : "Back"
  },
  {
    "code" : "34411009",
    "display" : "Broad ligament"
  },
  {
    "code" : "46862004",
    "display" : "Gluteal region"
  },
  {
    "code" : "2334006",
    "display" : "Calyx"
  },
  {
    "code" : "60819002",
    "display" : "Cheek"
  },
  {
    "code" : "28726007",
    "display" : "Cornea"
  },
  {
    "code" : "117590005",
    "display" : "Ear"
  },
  {
    "code" : "53342003",
    "display" : "Endo-nasal"
  },
  {
    "code" : "18962004",
    "display" : "Endo-nasopharyngeal"
  },
  {
    "code" : "76784001",
    "display" : "Vagina"
  },
  {
    "code" : "59820001",
    "display" : "Endo-vascular"
  },
  {
    "code" : "48367006",
    "display" : "Endo-vesical"
  },
  {
    "code" : "27947004",
    "display" : "Epigastric region"
  },
  {
    "code" : "80243003",
    "display" : "Eyelid"
  },
  {
    "code" : "89545001",
    "display" : "Face"
  },
  {
    "code" : "58602004",
    "display" : "Flank"
  },
  {
    "code" : "79361005",
    "display" : "Fontanel of skull"
  },
  {
    "code" : "11708003",
    "display" : "Suprapubic region"
  },
  {
    "code" : "170887008",
    "display" : "Submental"
  },
  {
    "code" : "81502006",
    "display" : "Hypopharynx"
  },
  {
    "code" : "131183008",
    "display" : "Intra-articular"
  },
  {
    "code" : "1101003",
    "display" : "Intracranial"
  },
  {
    "code" : "133945003",
    "display" : "Left hypochondriac region"
  },
  {
    "code" : "85119005",
    "display" : "Left inguinal region"
  },
  {
    "code" : "68505006",
    "display" : "Left lower quadrant of abdomen"
  },
  {
    "code" : "1017210004",
    "display" : "Left lumbar region"
  },
  {
    "code" : "86367003",
    "display" : "Left upper quadrant of abdomen"
  },
  {
    "code" : "19100000",
    "display" : "Lower inner quadrant of breast"
  },
  {
    "code" : "33564002",
    "display" : "Lower outer quadrant of breast"
  },
  {
    "code" : "52612000",
    "display" : "Lumbar region"
  },
  {
    "code" : "39607008",
    "display" : "Lung"
  },
  {
    "code" : "123851003",
    "display" : "Mouth"
  },
  {
    "code" : "45206002",
    "display" : "Nose"
  },
  {
    "code" : "113346000",
    "display" : "Omental bursa"
  },
  {
    "code" : "27398004",
    "display" : "Omentum"
  },
  {
    "code" : "15497006",
    "display" : "Ovary"
  },
  {
    "code" : "91691001",
    "display" : "Parasternal"
  },
  {
    "code" : "18911002",
    "display" : "Penis"
  },
  {
    "code" : "38864007",
    "display" : "Perineum"
  },
  {
    "code" : "32361000",
    "display" : "Popliteal fossa"
  },
  {
    "code" : "25990002",
    "display" : "Renal pelvis"
  },
  {
    "code" : "82849001",
    "display" : "Retroperitoneum"
  },
  {
    "code" : "133946002",
    "display" : "Right hypochondriac region"
  },
  {
    "code" : "37117007",
    "display" : "Right inguinal region"
  },
  {
    "code" : "48544008",
    "display" : "Right lower quadrant of abdomen"
  },
  {
    "code" : "1017211000",
    "display" : "Right lumbar region"
  },
  {
    "code" : "50519007",
    "display" : "Right upper quadrant of abdomen"
  },
  {
    "code" : "41695006",
    "display" : "Scalp"
  },
  {
    "code" : "18619003",
    "display" : "Sclera"
  },
  {
    "code" : "20233005",
    "display" : "Scrotum"
  },
  {
    "code" : "2748008",
    "display" : "Spinal cord"
  },
  {
    "code" : "19695001",
    "display" : "Subcostal"
  },
  {
    "code" : "5713008",
    "display" : "Submandibular area"
  },
  {
    "code" : "5076001",
    "display" : "Subxiphoid"
  },
  {
    "code" : "77621008",
    "display" : "Supraclavicular region of neck"
  },
  {
    "code" : "26493002",
    "display" : "Suprasternal notch"
  },
  {
    "code" : "21974007",
    "display" : "Tongue"
  },
  {
    "code" : "90290004",
    "display" : "Umbilical region"
  },
  {
    "code" : "77831004",
    "display" : "Upper inner quadrant of breast"
  },
  {
    "code" : "76365002",
    "display" : "Upper outer quadrant of breast"
  },
  {
    "code" : "312288001",
    "display" : "Vascular graft"
  },
  {
    "code" : "21814001",
    "display" : "Ventricle"
  },
  {
    "code" : "45292006",
    "display" : "Vulva"
  }]
}

```
