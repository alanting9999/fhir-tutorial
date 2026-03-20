---
title: "第 21 課：情境演練 - 門診就醫紀錄"
weight: 21
---

## 本課目標

用**一步一步的操作流程**，在你的 FHIR Server 上建立一次完整的門診就醫紀錄，並練習各種查詢。

這是一個「跟著做」的實戰練習課。

---

## 情境描述

```
病人：陳美麗，女性，1985/08/20，身分證 F234567890
日期：2024/02/15
地點：新光醫院（醫事機構代碼：0101090517）
醫師：林醫師（醫事人員代碼：KP00005678）

就醫經過：
1. 陳美麗因頭暈、疲倦到新光醫院門診
2. 林醫師量測生命徵象：
   - 血壓：收縮壓 145 / 舒張壓 92 mmHg
   - 心跳：88 次/分
   - 體溫：36.8°C
3. 林醫師安排抽血檢查：
   - 空腹血糖：135 mg/dL（偏高）
   - HbA1c：6.8%（偏高）
   - 膽固醇：220 mg/dL（偏高）
4. 診斷：
   - 主診斷：高血壓 (I10)
   - 次診斷：糖尿病前期 (R73.03)
5. 開立處方：
   - Amlodipine 5mg QD（降血壓藥，每日一次）
   - Metformin 500mg BID（降血糖藥，每日兩次）
```

---

## 步驟 1：建立基本資料（Patient、Practitioner、Organization）

在 Postman 中：
- 方法：**POST**
- 網址：`{{base_url}}`
- Header：`Content-Type: application/fhir+json`
- Body：

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:pat-chen",
      "resource": {
        "resourceType": "Patient",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Patient-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "type": {
              "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NNxxx" }],
              "text": "身分證字號"
            },
            "system": "http://www.moi.gov.tw/twid",
            "value": "F234567890"
          }
        ],
        "active": true,
        "name": [
          {
            "use": "official",
            "text": "陳美麗",
            "family": "陳",
            "given": ["美麗"]
          }
        ],
        "gender": "female",
        "birthDate": "1985-08-20",
        "telecom": [
          { "system": "phone", "value": "0933-222-111", "use": "mobile" }
        ],
        "address": [
          {
            "use": "home",
            "text": "220新北市板橋區文化路一段200號",
            "city": "新北市",
            "district": "板橋區",
            "postalCode": "220",
            "country": "TW"
          }
        ]
      },
      "request": { "method": "POST", "url": "Patient" }
    },
    {
      "fullUrl": "urn:uuid:prac-lin",
      "resource": {
        "resourceType": "Practitioner",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Practitioner-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/practitioner-identifier-tw",
            "value": "KP00005678"
          }
        ],
        "name": [{ "use": "official", "text": "林醫師" }],
        "qualification": [
          {
            "code": {
              "coding": [
                { "system": "http://snomed.info/sct", "code": "394802001", "display": "General medicine" }
              ],
              "text": "一般內科"
            }
          }
        ]
      },
      "request": { "method": "POST", "url": "Practitioner" }
    },
    {
      "fullUrl": "urn:uuid:org-skh",
      "resource": {
        "resourceType": "Organization",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Organization-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/organization-identifier-tw",
            "value": "0101090517"
          }
        ],
        "name": "新光醫院",
        "telecom": [{ "system": "phone", "value": "02-2833-2211" }],
        "address": [
          {
            "text": "111台北市士林區文昌路95號",
            "city": "台北市",
            "district": "士林區",
            "postalCode": "111"
          }
        ]
      },
      "request": { "method": "POST", "url": "Organization" }
    }
  ]
}
```

**送出後，記下三個 Resource 的 ID。**

例如回應中：
- Patient ID = `1001`
- Practitioner ID = `1002`
- Organization ID = `1003`

---

## 步驟 2：建立就醫事件（Encounter）

將下方的 Patient/Practitioner/Organization ID 替換成你實際拿到的 ID。

```json
{
  "resourceType": "Encounter",
  "meta": {
    "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Encounter-twcore"]
  },
  "status": "finished",
  "class": {
    "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
    "code": "AMB",
    "display": "ambulatory"
  },
  "type": [
    {
      "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode", "code": "AMB" }],
      "text": "門診"
    }
  ],
  "subject": {
    "reference": "Patient/1001",
    "display": "陳美麗"
  },
  "participant": [
    {
      "type": [
        {
          "coding": [
            { "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType", "code": "PPRF", "display": "primary performer" }
          ]
        }
      ],
      "individual": {
        "reference": "Practitioner/1002",
        "display": "林醫師"
      }
    }
  ],
  "period": {
    "start": "2024-02-15T09:00:00+08:00",
    "end": "2024-02-15T10:00:00+08:00"
  },
  "reasonCode": [
    {
      "text": "頭暈、疲倦"
    }
  ],
  "serviceProvider": {
    "reference": "Organization/1003",
    "display": "新光醫院"
  }
}
```

POST 到 `{{base_url}}/Encounter`，記下 Encounter ID（例如 `1004`）。

---

## 步驟 3：建立生命徵象（Observation x 3）

用 Transaction Bundle 一次建立三筆：

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "85354-9", "display": "Blood pressure panel" }],
          "text": "血壓"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:10:00+08:00",
        "component": [
          {
            "code": {
              "coding": [{ "system": "http://loinc.org", "code": "8480-6", "display": "Systolic blood pressure" }],
              "text": "收縮壓"
            },
            "valueQuantity": { "value": 145, "unit": "mmHg", "system": "http://unitsofmeasure.org", "code": "mm[Hg]" },
            "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }] }]
          },
          {
            "code": {
              "coding": [{ "system": "http://loinc.org", "code": "8462-4", "display": "Diastolic blood pressure" }],
              "text": "舒張壓"
            },
            "valueQuantity": { "value": 92, "unit": "mmHg", "system": "http://unitsofmeasure.org", "code": "mm[Hg]" },
            "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }] }]
          }
        ]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "8867-4", "display": "Heart rate" }],
          "text": "心跳"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:10:00+08:00",
        "valueQuantity": { "value": 88, "unit": "beats/min", "system": "http://unitsofmeasure.org", "code": "/min" }
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "8310-5", "display": "Body temperature" }],
          "text": "體溫"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:10:00+08:00",
        "valueQuantity": { "value": 36.8, "unit": "°C", "system": "http://unitsofmeasure.org", "code": "Cel" }
      },
      "request": { "method": "POST", "url": "Observation" }
    }
  ]
}
```

### 注意：血壓用 component

血壓比較特殊，收縮壓和舒張壓是**同一筆 Observation 的兩個 component**，而不是兩筆獨立的 Observation。

```
Observation（血壓 85354-9）
├── component[0]: 收縮壓（8480-6）= 145 mmHg
└── component[1]: 舒張壓（8462-4）= 92 mmHg
```

---

## 步驟 4：建立檢驗結果（Observation x 3）

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "1558-6", "display": "Fasting glucose" }],
          "text": "空腹血糖"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:30:00+08:00",
        "valueQuantity": { "value": 135, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }] }],
        "referenceRange": [{ "low": { "value": 70, "unit": "mg/dL" }, "high": { "value": 100, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "4548-4", "display": "Hemoglobin A1c" }],
          "text": "糖化血色素 HbA1c"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:30:00+08:00",
        "valueQuantity": { "value": 6.8, "unit": "%", "system": "http://unitsofmeasure.org", "code": "%" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }] }],
        "referenceRange": [{ "low": { "value": 4.0, "unit": "%" }, "high": { "value": 5.6, "unit": "%" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "2093-3", "display": "Cholesterol total" }],
          "text": "總膽固醇"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "effectiveDateTime": "2024-02-15T09:30:00+08:00",
        "valueQuantity": { "value": 220, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }] }],
        "referenceRange": [{ "high": { "value": 200, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    }
  ]
}
```

---

## 步驟 5：建立診斷（Condition x 2）

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "Condition",
        "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
        "verificationStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status", "code": "confirmed" }] },
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-category", "code": "encounter-diagnosis" }] }],
        "code": {
          "coding": [{ "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "I10", "display": "Essential (primary) hypertension" }],
          "text": "高血壓"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "asserter": { "reference": "Practitioner/1002" }
      },
      "request": { "method": "POST", "url": "Condition" }
    },
    {
      "resource": {
        "resourceType": "Condition",
        "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
        "verificationStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status", "code": "confirmed" }] },
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-category", "code": "encounter-diagnosis" }] }],
        "code": {
          "coding": [{ "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "R73.03", "display": "Prediabetes" }],
          "text": "糖尿病前期"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "asserter": { "reference": "Practitioner/1002" }
      },
      "request": { "method": "POST", "url": "Condition" }
    }
  ]
}
```

---

## 步驟 6：建立處方（MedicationRequest x 2）

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": {
        "resourceType": "MedicationRequest",
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": {
          "coding": [{ "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "17767", "display": "Amlodipine" }],
          "text": "Amlodipine 5mg（脈優）"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "authoredOn": "2024-02-15",
        "requester": { "reference": "Practitioner/1002", "display": "林醫師" },
        "dosageInstruction": [
          {
            "text": "每日一次，每次一顆，早餐後口服",
            "timing": { "code": { "coding": [{ "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/medication-frequency-nhi-tw", "code": "QD", "display": "每日一次" }] } },
            "route": { "coding": [{ "system": "http://snomed.info/sct", "code": "26643006", "display": "Oral route" }], "text": "口服" },
            "doseAndRate": [{ "doseQuantity": { "value": 1, "unit": "TAB" } }]
          }
        ],
        "dispenseRequest": {
          "quantity": { "value": 28, "unit": "TAB" },
          "expectedSupplyDuration": { "value": 28, "unit": "d", "system": "http://unitsofmeasure.org", "code": "d" }
        }
      },
      "request": { "method": "POST", "url": "MedicationRequest" }
    },
    {
      "resource": {
        "resourceType": "MedicationRequest",
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": {
          "coding": [{ "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "6809", "display": "Metformin" }],
          "text": "Metformin 500mg（庫魯化）"
        },
        "subject": { "reference": "Patient/1001" },
        "encounter": { "reference": "Encounter/1004" },
        "authoredOn": "2024-02-15",
        "requester": { "reference": "Practitioner/1002", "display": "林醫師" },
        "dosageInstruction": [
          {
            "text": "每日兩次，每次一顆，飯後口服",
            "timing": { "code": { "coding": [{ "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/medication-frequency-nhi-tw", "code": "BID", "display": "每日兩次" }] } },
            "route": { "coding": [{ "system": "http://snomed.info/sct", "code": "26643006", "display": "Oral route" }], "text": "口服" },
            "doseAndRate": [{ "doseQuantity": { "value": 1, "unit": "TAB" } }]
          }
        ],
        "dispenseRequest": {
          "quantity": { "value": 56, "unit": "TAB" },
          "expectedSupplyDuration": { "value": 28, "unit": "d", "system": "http://unitsofmeasure.org", "code": "d" }
        }
      },
      "request": { "method": "POST", "url": "MedicationRequest" }
    }
  ]
}
```

---

## 步驟 7：查詢練習

現在資料都建好了，試試以下搜尋：

### 查詢 1：陳美麗的所有資料

```
GET {{base_url}}/Patient?identifier=http://www.moi.gov.tw/twid|F234567890&_format=json
```

### 查詢 2：這次門診的所有檢驗結果

```
GET {{base_url}}/Observation?encounter=Encounter/1004&_format=json
```

### 查詢 3：只看生命徵象

```
GET {{base_url}}/Observation?patient=Patient/1001&category=vital-signs&_format=json
```

### 查詢 4：只看檢驗室報告

```
GET {{base_url}}/Observation?patient=Patient/1001&category=laboratory&_format=json
```

### 查詢 5：陳美麗的所有診斷

```
GET {{base_url}}/Condition?patient=Patient/1001&_format=json
```

### 查詢 6：陳美麗目前的用藥

```
GET {{base_url}}/MedicationRequest?patient=Patient/1001&status=active&_format=json
```

### 查詢 7：一次帶出病人和所有相關資料

```
GET {{base_url}}/Patient?_id=1001&_revinclude=Observation:patient&_revinclude=Condition:patient&_revinclude=MedicationRequest:patient&_format=json
```

### 查詢 8：查特定檢驗項目的歷史趨勢

```
GET {{base_url}}/Observation?patient=Patient/1001&code=1558-6&_sort=-date&_format=json
```

---

## 完整的資料關係圖

```
Organization（新光醫院 0101090517）
        ↑ serviceProvider
        |
Encounter（2024/02/15 門診）←─participant─→ Practitioner（林醫師 KP00005678）
        ↑ encounter                                ↑ requester/performer/asserter
        |                                          |
        ├── Observation（血壓 145/92 mmHg）         |
        ├── Observation（心跳 88 /min）             |
        ├── Observation（體溫 36.8°C）              |
        ├── Observation（空腹血糖 135 mg/dL）       |
        ├── Observation（HbA1c 6.8%）               |
        ├── Observation（膽固醇 220 mg/dL）         |
        ├── Condition（高血壓 I10）─────────────────┤
        ├── Condition（糖尿病前期 R73.03）──────────┤
        ├── MedicationRequest（Amlodipine QD）─────┤
        └── MedicationRequest（Metformin BID）─────┘
                |
        ↓ subject（全部指向）
Patient（陳美麗 F234567890）
```

**一次門診 = 1 Patient + 1 Practitioner + 1 Organization + 1 Encounter + 6 Observations + 2 Conditions + 2 MedicationRequests = 共 13 個 Resource**

---

## 本課重點整理

1. 一次完整的門診紀錄涉及**多種 Resource 的協作**
2. 建議按順序建立：基本資料 → Encounter → Observation → Condition → MedicationRequest
3. 血壓用 **component** 結構（收縮壓和舒張壓在同一筆 Observation）
4. 生命徵象的 category 是 `vital-signs`，檢驗的 category 是 `laboratory`
5. 用 `_revinclude` 可以一次查出病人的所有關聯資料

---

> 下一課：第 22 課 — 完整情境演練：檢驗報告交換
