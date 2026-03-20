---
title: "第 18 課：台灣健保代碼與 ICD-10"
weight: 18
---

## 為什麼這課很重要？

在台灣的醫療體系中，幾乎所有看診、檢查、開藥都跟**健保**有關。

如果你做的 FHIR 系統要跟台灣的醫療實務接軌，就必須了解：
- 診斷怎麼用 ICD-10 代碼
- 藥品怎麼用健保藥品代碼
- 診療項目怎麼用健保診療代碼
- 醫療機構怎麼識別

---

## 一、ICD-10-CM — 疾病診斷碼

### 什麼是 ICD-10？

**ICD = International Classification of Diseases（國際疾病分類）**

- 由世界衛生組織（WHO）制定
- 目前使用的是第 10 版修訂版（ICD-10-CM）
- 台灣的健保申報和病歷記錄都使用 ICD-10-CM

### ICD-10-CM 的結構

```
X  00  .  0  00
|   |     |   |
|   |     |   └── 更細的分類（第 5-7 碼）
|   |     └────── 小數點後的分類（第 4 碼）
|   └──────────── 類別（第 2-3 碼）
└──────────────── 章節字母（第 1 碼）
```

### 常見的 ICD-10-CM 代碼

| 代碼 | 疾病 |
|------|------|
| J06.9 | 急性上呼吸道感染（感冒） |
| J18.9 | 肺炎 |
| E11.9 | 第二型糖尿病 |
| I10 | 高血壓 |
| K21.0 | 胃食道逆流 |
| M54.5 | 下背痛 |
| R50.9 | 發燒 |
| N39.0 | 泌尿道感染 |
| J45.909 | 氣喘 |
| E78.5 | 高血脂 |

### 在 FHIR Condition 中使用 ICD-10-CM

```json
{
  "resourceType": "Condition",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Condition-twcore"
    ]
  },
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
        "code": "active"
      }
    ]
  },
  "verificationStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status",
        "code": "confirmed"
      }
    ]
  },
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/condition-category",
          "code": "encounter-diagnosis",
          "display": "Encounter Diagnosis"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/sid/icd-10-cm",
        "code": "E11.9",
        "display": "Type 2 diabetes mellitus without complications"
      }
    ],
    "text": "第二型糖尿病"
  },
  "subject": {
    "reference": "Patient/123",
    "display": "王小明"
  },
  "encounter": {
    "reference": "Encounter/456"
  },
  "onsetDateTime": "2020-03-15",
  "asserter": {
    "reference": "Practitioner/789",
    "display": "陳醫師"
  }
}
```

### 重點欄位

| 欄位 | 說明 |
|------|------|
| `code.coding.system` | 必須是 `http://hl7.org/fhir/sid/icd-10-cm` |
| `code.coding.code` | ICD-10-CM 代碼（如 E11.9） |
| `code.text` | 中文描述 |
| `clinicalStatus` | 臨床狀態（active/resolved/inactive） |
| `verificationStatus` | 確認狀態（confirmed/unconfirmed/provisional） |

---

## 二、台灣健保藥品代碼

### 健保藥品代碼的結構

台灣健保署的藥品代碼格式通常如下：

```
AC12345100
||      ||
|└──────┘└── 劑型/規格碼
└─────────── 廠商碼
```

### 在 FHIR MedicationRequest 中使用

```json
{
  "resourceType": "MedicationRequest",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/MedicationRequest-twcore"
    ]
  },
  "status": "active",
  "intent": "order",
  "medicationCodeableConcept": {
    "coding": [
      {
        "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/medication-nhi-tw",
        "code": "AC12345100",
        "display": "某藥品名稱 500mg"
      },
      {
        "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
        "code": "161",
        "display": "Acetaminophen"
      }
    ],
    "text": "普拿疼 500mg"
  },
  "subject": {
    "reference": "Patient/123"
  },
  "authoredOn": "2024-01-20",
  "requester": {
    "reference": "Practitioner/789",
    "display": "陳醫師"
  },
  "dosageInstruction": [
    {
      "text": "每日三次，每次一顆，飯後口服",
      "timing": {
        "code": {
          "coding": [
            {
              "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/medication-frequency-nhi-tw",
              "code": "TID",
              "display": "每日三次"
            }
          ]
        }
      },
      "route": {
        "coding": [
          {
            "system": "http://snomed.info/sct",
            "code": "26643006",
            "display": "Oral route"
          }
        ],
        "text": "口服"
      },
      "doseAndRate": [
        {
          "doseQuantity": {
            "value": 1,
            "unit": "TAB",
            "system": "http://terminology.hl7.org/CodeSystem/v3-orderableDrugForm",
            "code": "TAB"
          }
        }
      ]
    }
  ],
  "dispenseRequest": {
    "numberOfRepeatsAllowed": 0,
    "quantity": {
      "value": 21,
      "unit": "TAB"
    },
    "expectedSupplyDuration": {
      "value": 7,
      "unit": "d",
      "system": "http://unitsofmeasure.org",
      "code": "d"
    }
  }
}
```

### 重點說明

| 部分 | 說明 |
|------|------|
| `medicationCodeableConcept` | 同時放健保碼和國際碼（RxNorm） |
| `dosageInstruction.timing` | 用藥頻率（TID = 每日三次） |
| `dosageInstruction.route` | 給藥途徑（口服） |
| `dispenseRequest.quantity` | 總共給幾顆（21 顆 = 7 天 x 每日 3 次） |
| `dispenseRequest.expectedSupplyDuration` | 給藥天數（7 天） |

### 台灣常用的用藥頻率代碼

| 代碼 | 中文 | 頻率 |
|------|------|------|
| QD | 每日一次 | 1 次/天 |
| BID | 每日二次 | 2 次/天 |
| TID | 每日三次 | 3 次/天 |
| QID | 每日四次 | 4 次/天 |
| QOD | 隔日一次 | 1 次/2天 |
| PRN | 需要時使用 | 不固定 |
| HS | 睡前 | 1 次/天 |
| AC | 飯前 | 配合三餐 |
| PC | 飯後 | 配合三餐 |
| STAT | 立即 | 一次性 |

---

## 三、台灣健保診療代碼

### 診療項目（醫令）代碼

台灣健保的診療項目也有自己的代碼系統，用在 Procedure 或 ServiceRequest 中：

```json
{
  "resourceType": "Procedure",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Procedure-twcore"
    ]
  },
  "status": "completed",
  "code": {
    "coding": [
      {
        "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/icd-10-pcs-2021-tw",
        "code": "某診療代碼",
        "display": "某診療名稱"
      }
    ],
    "text": "一般門診診察費"
  },
  "subject": {
    "reference": "Patient/123"
  },
  "encounter": {
    "reference": "Encounter/456"
  },
  "performedDateTime": "2024-01-20"
}
```

---

## 四、台灣醫療機構識別

### Organization（醫療機構）

```json
{
  "resourceType": "Organization",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Organization-twcore"
    ]
  },
  "identifier": [
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "PRN"
          }
        ]
      },
      "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/organization-identifier-tw",
      "value": "0401180014"
    }
  ],
  "type": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/organization-type",
          "code": "prov",
          "display": "Healthcare Provider"
        }
      ]
    }
  ],
  "name": "臺大醫院",
  "telecom": [
    {
      "system": "phone",
      "value": "02-2312-3456"
    }
  ],
  "address": [
    {
      "text": "100台北市中正區常德街1號",
      "city": "台北市",
      "district": "中正區",
      "postalCode": "100"
    }
  ]
}
```

### 重點

- `identifier.system`：台灣醫事機構代碼系統
- `identifier.value`：該醫院的醫事機構代碼（10 碼）

---

## 五、Practitioner（醫事人員）

```json
{
  "resourceType": "Practitioner",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Practitioner-twcore"
    ]
  },
  "identifier": [
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "MD"
          }
        ]
      },
      "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/practitioner-identifier-tw",
      "value": "KP00001234"
    }
  ],
  "name": [
    {
      "use": "official",
      "text": "陳醫師"
    }
  ],
  "qualification": [
    {
      "code": {
        "coding": [
          {
            "system": "http://snomed.info/sct",
            "code": "394802001",
            "display": "General medicine"
          }
        ],
        "text": "一般醫學科"
      }
    }
  ]
}
```

---

## 六、完整情境：一次門診的代碼使用

```
病人：王小明（身分證：A123456789）
日期：2024/01/20
醫院：臺大醫院（醫事機構代碼：0401180014）
醫師：陳醫師

主訴：喉嚨痛、發燒兩天
診斷：急性上呼吸道感染 (ICD-10: J06.9)
處方：
  - 普拿疼 500mg (健保碼: AC12345100) TID x 7天
  - 喉糖 (健保碼: AC67890200) QID x 7天
檢驗：
  - 體溫 38.2°C (LOINC: 8310-5)
  - CRP 12.5 mg/L (LOINC: 1988-5)
```

### 各環節使用的代碼系統對照

| 資料 | Resource | 代碼系統 | 代碼 |
|------|----------|---------|------|
| 病人身分 | Patient.identifier | 內政部身分證 | A123456789 |
| 醫院 | Organization.identifier | 醫事機構代碼 | 0401180014 |
| 診斷 | Condition.code | ICD-10-CM | J06.9 |
| 藥品 | MedicationRequest.medication | 健保藥品碼 | AC12345100 |
| 用藥頻率 | dosageInstruction.timing | 健保頻率碼 | TID |
| 體溫 | Observation.code | LOINC | 8310-5 |
| CRP | Observation.code | LOINC | 1988-5 |

---

## 本課重點整理

1. **ICD-10-CM** 用於疾病診斷，放在 `Condition.code`，system 為 `http://hl7.org/fhir/sid/icd-10-cm`
2. **健保藥品代碼** 放在 `MedicationRequest.medicationCodeableConcept`
3. **LOINC** 用於檢驗項目，放在 `Observation.code`
4. **醫事機構代碼** 放在 `Organization.identifier`
5. 建議同時放台灣本地代碼和國際代碼（增加互通性）
6. 用藥頻率有台灣常用的簡寫（QD、BID、TID、QID 等）

---

## 小測驗

1. 「第二型糖尿病」的 ICD-10-CM 代碼是什麼？
2. 在 FHIR 中，ICD-10-CM 的 system URI 是什麼？
3. TID 代表什麼用藥頻率？
4. 為什麼建議同時放健保代碼和國際代碼（如 RxNorm）？

---

> 下一課：第 19 課 — 台灣常用的 FHIR Resource 實務應用
