# 57 オーダ処理区分：v2 ORDER CONTROL - COSMOS-H 共通領域 Terminology Draft Sample v0.1.0

* [**Table of Contents**](toc.md)
* [**Artifacts Summary**](artifacts.md)
* **57 オーダ処理区分：v2 ORDER CONTROL**

## CodeSystem: 57 オーダ処理区分：v2 ORDER CONTROL (Experimental) 

| | |
| :--- | :--- |
| *Official URL*:https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-control-hl7v2 | *Version*: |
| Draft as of 2026-12-03 | *Computable Name*:CosmosHOrderControlHl7v2CS |

 
説明自由文：v2 ORDER CONTROL 
コード体系URI：http://terminology.hl7.org/CodeSystem/v2-0119 
出典の版・時点：2.9 
収載範囲：FHIR Value set/code system definition for HL7 v2 table 0119 ( ORDER CONTROL) content=complete。再帰的に全階層を展開。 
引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0119/index.html 配布元: https://hl7.org/fhir/R4/definitions.json.zip 
権利表示・利用条件：引用先の公開条件・利用条件を参照。 
備考情報：原出典のコード・表示名を保持。 

 This Code system is referenced in the content logical definition of the following value sets: 

* This CodeSystem is not used here; it may be used elsewhere (e.g. specifications and/or implementations that use this content)



## Resource Content

```json
{
  "resourceType" : "CodeSystem",
  "id" : "cs-order-control-hl7v2",
  "language" : "ja",
  "url" : "https://example.org/fhir/cosmos-h/common-terminology/CodeSystem/cs-order-control-hl7v2",
  "name" : "CosmosHOrderControlHl7v2CS",
  "title" : "57 オーダ処理区分：v2 ORDER CONTROL",
  "status" : "draft",
  "experimental" : true,
  "date" : "2026-12-03T15:20:59+09:00",
  "description" : "説明自由文：v2 ORDER CONTROL\n\nコード体系URI：http://terminology.hl7.org/CodeSystem/v2-0119\n\n出典の版・時点：2.9\n\n収載範囲：FHIR Value set/code system definition for HL7 v2 table 0119 ( ORDER CONTROL)\ncontent=complete。再帰的に全階層を展開。\n\n引用ベースとなったマスタ出典名またはURL：https://hl7.org/fhir/R4/v2/0119/index.html\n配布元: https://hl7.org/fhir/R4/definitions.json.zip\n\n権利表示・利用条件：引用先の公開条件・利用条件を参照。\n\n備考情報：原出典のコード・表示名を保持。",
  "jurisdiction" : [{
    "coding" : [{
      "system" : "urn:iso:std:iso:3166",
      "code" : "JP"
    }]
  }],
  "caseSensitive" : true,
  "content" : "complete",
  "count" : 58,
  "concept" : [{
    "code" : "AF",
    "display" : "Order/service refill request approval"
  },
  {
    "code" : "CA",
    "display" : "Cancel order/service request"
  },
  {
    "code" : "CH",
    "display" : "Child order/service"
  },
  {
    "code" : "CN",
    "display" : "Combined result"
  },
  {
    "code" : "CP",
    "display" : "Cancel process step"
  },
  {
    "code" : "CR",
    "display" : "Canceled as requested"
  },
  {
    "code" : "DC",
    "display" : "Discontinue order/service request"
  },
  {
    "code" : "DE",
    "display" : "Data errors"
  },
  {
    "code" : "DF",
    "display" : "Order/service refill request denied"
  },
  {
    "code" : "DR",
    "display" : "Discontinued as requested"
  },
  {
    "code" : "FU",
    "display" : "Order/service refilled, unsolicited"
  },
  {
    "code" : "HD",
    "display" : "Hold order request"
  },
  {
    "code" : "HR",
    "display" : "On hold as requested"
  },
  {
    "code" : "LI",
    "display" : "Link order/service to patient care problem or goal"
  },
  {
    "code" : "MC",
    "display" : "Miscellaneous Charge - not associated with an order"
  },
  {
    "code" : "NA",
    "display" : "Number assigned"
  },
  {
    "code" : "NR",
    "display" : "Notification Received"
  },
  {
    "code" : "NW",
    "display" : "New order/service"
  },
  {
    "code" : "OC",
    "display" : "Order/service canceled"
  },
  {
    "code" : "OD",
    "display" : "Order/service discontinued"
  },
  {
    "code" : "OE",
    "display" : "Order/service released"
  },
  {
    "code" : "OF",
    "display" : "Order/service refilled as requested"
  },
  {
    "code" : "OH",
    "display" : "Order/service held"
  },
  {
    "code" : "OK",
    "display" : "Order/service accepted & OK"
  },
  {
    "code" : "OP",
    "display" : "Notification of order for outside dispense"
  },
  {
    "code" : "OR",
    "display" : "Released as requested"
  },
  {
    "code" : "PA",
    "display" : "Parent order/service"
  },
  {
    "code" : "PR",
    "display" : "Previous Results with new order/service"
  },
  {
    "code" : "PY",
    "display" : "Notification of replacement order for outside dispense"
  },
  {
    "code" : "RA",
    "display" : "Recommendation Accepted"
  },
  {
    "code" : "RC",
    "display" : "Recommended Change"
  },
  {
    "code" : "RD",
    "display" : "Recommendation Declined"
  },
  {
    "code" : "RE",
    "display" : "Observations/Performed Service to follow"
  },
  {
    "code" : "RF",
    "display" : "Refill order/service request"
  },
  {
    "code" : "RL",
    "display" : "Release previous hold"
  },
  {
    "code" : "RO",
    "display" : "Replacement order"
  },
  {
    "code" : "RP",
    "display" : "Order/service replace request"
  },
  {
    "code" : "RQ",
    "display" : "Replaced as requested"
  },
  {
    "code" : "RR",
    "display" : "Request received"
  },
  {
    "code" : "RU",
    "display" : "Replaced unsolicited"
  },
  {
    "code" : "SC",
    "display" : "Status changed"
  },
  {
    "code" : "SN",
    "display" : "Send order/service number"
  },
  {
    "code" : "SQ",
    "display" : "Supplemented as requested"
  },
  {
    "code" : "SR",
    "display" : "Response to send order/service status request"
  },
  {
    "code" : "SS",
    "display" : "Send order/service status request"
  },
  {
    "code" : "SU",
    "display" : "Supplement this order"
  },
  {
    "code" : "UA",
    "display" : "Unable to accept order/service"
  },
  {
    "code" : "UC",
    "display" : "Unable to cancel"
  },
  {
    "code" : "UD",
    "display" : "Unable to discontinue"
  },
  {
    "code" : "UF",
    "display" : "Unable to refill"
  },
  {
    "code" : "UH",
    "display" : "Unable to put on hold"
  },
  {
    "code" : "UM",
    "display" : "Unable to replace"
  },
  {
    "code" : "UN",
    "display" : "Unlink order/service from patient care problem or goal"
  },
  {
    "code" : "UR",
    "display" : "Unable to release"
  },
  {
    "code" : "UX",
    "display" : "Unable to change"
  },
  {
    "code" : "XO",
    "display" : "Change order/service request"
  },
  {
    "code" : "XR",
    "display" : "Changed as requested"
  },
  {
    "code" : "XX",
    "display" : "Order/service changed, unsol."
  }]
}

```
