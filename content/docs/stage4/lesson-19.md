---
title: "第 19 課：台灣 FHIR 實務應用"
weight: 19
---

## 本課目標

用三個**真實的台灣醫療情境**，示範如何組合多個 Resource 來表達完整的醫療紀錄。

---

## 情境一：門診就醫紀錄

### 故事

> 王小明（A123456789）2024/01/20 到臺大醫院看門診。
> 主訴喉嚨痛和發燒，陳醫師量了體溫 38.2°C。
> 診斷為急性上呼吸道感染（J06.9），開了普拿疼和喉糖。

### 需要的 Resource

```
Patient（王小明）
Practitioner（陳醫師）
Organization（臺大醫院）
Encounter（這次門診事件）
    ├── Condition（診斷：J06.9 感冒）
    ├── Observation（體溫 38.2°C）
    ├── MedicationRequest（普拿疼 TID x 7天）
    └── MedicationRequest（喉糖 QID x 7天）
```

### 完整的 Transaction Bundle

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:pat-wang",
      "resource": {
        "resourceType": "Patient",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Patient-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NNxxx" }] },
            "system": "http://www.moi.gov.tw/twid",
            "value": "A123456789"
          }
        ],
        "name": [{ "use": "official", "text": "王小明" }],
        "gender": "male",
        "birthDate": "1990-05-15"
      },
      "request": { "method": "POST", "url": "Patient" }
    },
    {
      "fullUrl": "urn:uuid:prac-chen",
      "resource": {
        "resourceType": "Practitioner",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Practitioner-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/practitioner-identifier-tw",
            "value": "KP00001234"
          }
        ],
        "name": [{ "use": "official", "text": "陳醫師" }]
      },
      "request": { "method": "POST", "url": "Practitioner" }
    },
    {
      "fullUrl": "urn:uuid:org-ntu",
      "resource": {
        "resourceType": "Organization",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Organization-twcore"]
        },
        "identifier": [
          {
            "use": "official",
            "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/organization-identifier-tw",
            "value": "0401180014"
          }
        ],
        "name": "臺大醫院"
      },
      "request": { "method": "POST", "url": "Organization" }
    },
    {
      "fullUrl": "urn:uuid:enc-visit",
      "resource": {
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
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
                "code": "AMB"
              }
            ],
            "text": "門診"
          }
        ],
        "subject": { "reference": "urn:uuid:pat-wang", "display": "王小明" },
        "participant": [
          {
            "type": [
              {
                "coding": [
                  {
                    "system": "http://terminology.hl7.org/CodeSystem/v3-ParticipationType",
                    "code": "PPRF",
                    "display": "primary performer"
                  }
                ]
              }
            ],
            "individual": { "reference": "urn:uuid:prac-chen", "display": "陳醫師" }
          }
        ],
        "period": {
          "start": "2024-01-20T09:00:00+08:00",
          "end": "2024-01-20T09:30:00+08:00"
        },
        "serviceProvider": { "reference": "urn:uuid:org-ntu", "display": "臺大醫院" }
      },
      "request": { "method": "POST", "url": "Encounter" }
    },
    {
      "fullUrl": "urn:uuid:cond-cold",
      "resource": {
        "resourceType": "Condition",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Condition-twcore"]
        },
        "clinicalStatus": {
          "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }]
        },
        "verificationStatus": {
          "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status", "code": "confirmed" }]
        },
        "category": [
          {
            "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-category", "code": "encounter-diagnosis" }]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://hl7.org/fhir/sid/icd-10-cm",
              "code": "J06.9",
              "display": "Acute upper respiratory infection, unspecified"
            }
          ],
          "text": "急性上呼吸道感染"
        },
        "subject": { "reference": "urn:uuid:pat-wang" },
        "encounter": { "reference": "urn:uuid:enc-visit" },
        "asserter": { "reference": "urn:uuid:prac-chen" }
      },
      "request": { "method": "POST", "url": "Condition" }
    },
    {
      "fullUrl": "urn:uuid:obs-temp",
      "resource": {
        "resourceType": "Observation",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Observation-twcore"]
        },
        "status": "final",
        "category": [
          {
            "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "vital-signs" }]
          }
        ],
        "code": {
          "coding": [
            { "system": "http://loinc.org", "code": "8310-5", "display": "Body temperature" }
          ],
          "text": "體溫"
        },
        "subject": { "reference": "urn:uuid:pat-wang" },
        "encounter": { "reference": "urn:uuid:enc-visit" },
        "performer": [{ "reference": "urn:uuid:prac-chen" }],
        "effectiveDateTime": "2024-01-20T09:10:00+08:00",
        "valueQuantity": {
          "value": 38.2,
          "unit": "°C",
          "system": "http://unitsofmeasure.org",
          "code": "Cel"
        },
        "interpretation": [
          {
            "coding": [
              { "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H", "display": "High" }
            ]
          }
        ]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "fullUrl": "urn:uuid:med-tylenol",
      "resource": {
        "resourceType": "MedicationRequest",
        "meta": {
          "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/MedicationRequest-twcore"]
        },
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": {
          "coding": [
            { "system": "http://www.nlm.nih.gov/research/umls/rxnorm", "code": "161", "display": "Acetaminophen" }
          ],
          "text": "普拿疼 500mg"
        },
        "subject": { "reference": "urn:uuid:pat-wang" },
        "encounter": { "reference": "urn:uuid:enc-visit" },
        "authoredOn": "2024-01-20",
        "requester": { "reference": "urn:uuid:prac-chen" },
        "dosageInstruction": [
          {
            "text": "每日三次，每次一顆，飯後口服",
            "timing": {
              "code": {
                "coding": [{ "system": "https://twcore.mohw.gov.tw/ig/twcore/CodeSystem/medication-frequency-nhi-tw", "code": "TID", "display": "每日三次" }]
              }
            },
            "route": {
              "coding": [{ "system": "http://snomed.info/sct", "code": "26643006", "display": "Oral route" }],
              "text": "口服"
            },
            "doseAndRate": [
              {
                "doseQuantity": { "value": 1, "unit": "TAB" }
              }
            ]
          }
        ],
        "dispenseRequest": {
          "quantity": { "value": 21, "unit": "TAB" },
          "expectedSupplyDuration": { "value": 7, "unit": "d", "system": "http://unitsofmeasure.org", "code": "d" }
        }
      },
      "request": { "method": "POST", "url": "MedicationRequest" }
    }
  ]
}
```

### 這個 Bundle 的關係圖

```
Organization（臺大醫院）
    ↑ serviceProvider
    |
Encounter（2024/01/20 門診）←─participant─→ Practitioner（陳醫師）
    ↑ encounter                                 ↑ requester / performer / asserter
    |                                           |
    ├── Condition（J06.9 感冒）─────────────────┤
    ├── Observation（體溫 38.2°C）──────────────┤
    └── MedicationRequest（普拿疼 TID x7天）───┘
         |
    ↓ subject（全部指向）
Patient（王小明 A123456789）
```

---

## 情境二：檢驗報告

### 故事

> 王小明 2024/01/25 回診抽血。
> 檢驗項目：空腹血糖、HbA1c、膽固醇、三酸甘油酯。
> 結果彙整成一份 DiagnosticReport。

### 需要的 Resource

```
DiagnosticReport（檢驗報告）
    ├── Observation（空腹血糖：126 mg/dL，偏高）
    ├── Observation（HbA1c：7.2%，偏高）
    ├── Observation（膽固醇：195 mg/dL，正常）
    └── Observation（三酸甘油酯：180 mg/dL，偏高）
```

### DiagnosticReport 的 JSON

```json
{
  "resourceType": "DiagnosticReport",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/DiagnosticReport-twcore"
    ]
  },
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v2-0074",
          "code": "LAB",
          "display": "Laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "24323-8",
        "display": "Comprehensive metabolic 2000 panel"
      }
    ],
    "text": "生化檢驗套組"
  },
  "subject": {
    "reference": "Patient/123",
    "display": "王小明"
  },
  "effectiveDateTime": "2024-01-25T08:00:00+08:00",
  "issued": "2024-01-25T14:00:00+08:00",
  "performer": [
    {
      "reference": "Organization/456",
      "display": "臺大醫院檢驗科"
    }
  ],
  "result": [
    { "reference": "Observation/obs-glucose", "display": "空腹血糖 126 mg/dL" },
    { "reference": "Observation/obs-hba1c", "display": "HbA1c 7.2%" },
    { "reference": "Observation/obs-chol", "display": "膽固醇 195 mg/dL" },
    { "reference": "Observation/obs-tg", "display": "三酸甘油酯 180 mg/dL" }
  ],
  "conclusion": "空腹血糖及HbA1c偏高，建議追蹤糖尿病；三酸甘油酯偏高，建議飲食控制。"
}
```

### 各 Observation 的 LOINC 代碼

| 檢驗項目 | LOINC Code | 單位 | 參考範圍 |
|---------|------------|------|---------|
| 空腹血糖 (Fasting Glucose) | 1558-6 | mg/dL | 70-100 |
| 糖化血色素 (HbA1c) | 4548-4 | % | 4.0-5.6 |
| 總膽固醇 (Cholesterol) | 2093-3 | mg/dL | < 200 |
| 三酸甘油酯 (Triglycerides) | 2571-8 | mg/dL | < 150 |
| 高密度脂蛋白 (HDL) | 2085-9 | mg/dL | > 40 |
| 低密度脂蛋白 (LDL) | 2089-1 | mg/dL | < 130 |
| 肌酸酐 (Creatinine) | 2160-0 | mg/dL | 0.7-1.3 |
| GOT (AST) | 1920-8 | U/L | 8-38 |
| GPT (ALT) | 1742-6 | U/L | 4-44 |
| 白血球 (WBC) | 6690-2 | 10*3/uL | 4.5-11.0 |
| 血紅素 (Hemoglobin) | 718-7 | g/dL | 12-16 |

> 這張表非常實用，建議收藏。在台灣做 FHIR 檢驗資料交換時幾乎都會用到。

---

## 情境三：轉診單（Document Bundle）

### 故事

> 陳醫師寫了一份轉診單，把王小明轉到新光醫院的內分泌科。
> 轉診單包含：病人資料、診斷、目前用藥、近期檢驗。

### Document Bundle 的結構

Document Bundle 的第一個 entry 必須是 **Composition**（目錄/封面頁）：

```json
{
  "resourceType": "Bundle",
  "type": "document",
  "timestamp": "2024-01-25T15:00:00+08:00",
  "entry": [
    {
      "resource": {
        "resourceType": "Composition",
        "status": "final",
        "type": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "57133-1",
              "display": "Referral note"
            }
          ],
          "text": "轉診單"
        },
        "subject": { "reference": "urn:uuid:pat-wang" },
        "date": "2024-01-25",
        "author": [{ "reference": "urn:uuid:prac-chen", "display": "陳醫師" }],
        "title": "轉診單 - 王小明",
        "section": [
          {
            "title": "診斷",
            "code": {
              "coding": [{ "system": "http://loinc.org", "code": "29308-4", "display": "Diagnosis" }]
            },
            "entry": [{ "reference": "urn:uuid:cond-dm" }]
          },
          {
            "title": "目前用藥",
            "code": {
              "coding": [{ "system": "http://loinc.org", "code": "10160-0", "display": "Medications" }]
            },
            "entry": [{ "reference": "urn:uuid:med-metformin" }]
          },
          {
            "title": "近期檢驗",
            "code": {
              "coding": [{ "system": "http://loinc.org", "code": "30954-2", "display": "Results" }]
            },
            "entry": [
              { "reference": "urn:uuid:obs-glucose" },
              { "reference": "urn:uuid:obs-hba1c" }
            ]
          },
          {
            "title": "轉診原因",
            "text": {
              "status": "generated",
              "div": "<div xmlns='http://www.w3.org/1999/xhtml'><p>病人血糖控制不佳，HbA1c 7.2%，建議轉內分泌科進一步評估治療。</p></div>"
            }
          }
        ]
      }
    },
    {
      "resource": {
        "resourceType": "Patient",
        "id": "pat-wang"
      }
    },
    {
      "resource": {
        "resourceType": "Condition",
        "id": "cond-dm"
      }
    },
    {
      "resource": {
        "resourceType": "MedicationRequest",
        "id": "med-metformin"
      }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "id": "obs-glucose"
      }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "id": "obs-hba1c"
      }
    }
  ]
}
```

### Composition 的結構

```
Composition（轉診單封面）
├── title: "轉診單 - 王小明"
├── author: 陳醫師
├── subject: 王小明
└── section（章節）
    ├── 診斷 → Condition（E11.9 糖尿病）
    ├── 目前用藥 → MedicationRequest（Metformin）
    ├── 近期檢驗 → Observation（血糖）、Observation（HbA1c）
    └── 轉診原因 → 純文字說明
```

**Composition 就像一本書的「目錄」，指引讀者去哪裡找哪些內容。**

---

## 三個情境的對照總結

| 情境 | Bundle 類型 | 核心 Resource | 用途 |
|------|-----------|--------------|------|
| 門診就醫 | transaction | Encounter | 記錄一次看診的所有資料 |
| 檢驗報告 | transaction | DiagnosticReport | 彙整多項檢驗結果 |
| 轉診單 | document | Composition | 產出一份正式文件 |

---

## 本課重點整理

1. 門診紀錄以 **Encounter** 為核心，串聯 Condition、Observation、MedicationRequest
2. 檢驗報告以 **DiagnosticReport** 為核心，串聯多個 Observation
3. 轉診單等文件用 **Document Bundle**，以 **Composition** 為封面目錄
4. 所有 Resource 都透過 **Reference** 互相連結
5. 常用的 LOINC 代碼表非常實用，建議收藏
6. Transaction Bundle 讓你一次建立所有資料，確保一致性

---

## 恭喜！第四階段完成！

到這裡，你已經掌握了台灣在地化的 FHIR 知識：
- TW Core IG 的架構和用途
- 台灣病人資料的正確寫法
- 健保代碼、ICD-10、LOINC 的使用
- 三種真實情境的完整範例

---

> 下一課：第 20 課 — 架設自己的 HAPI FHIR Server（進入第五階段：整合應用）
