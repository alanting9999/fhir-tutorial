---
title: "第 22 課：情境演練 - 檢驗報告交換"
weight: 22
---

## 情境描述

```
背景：
陳美麗在新光醫院看完門診後，林醫師建議她去台大醫院做更詳細的檢查。
陳美麗帶著轉診單去台大醫院，做了一套完整的代謝症候群篩檢。

台大醫院需要：
1. 接收新光醫院的轉診資料
2. 完成新的檢驗
3. 產出一份正式的 DiagnosticReport
4. 把檢驗結果回傳給新光醫院

這就是典型的「跨院檢驗報告交換」場景。
```

---

## 階段一：新光醫院送出轉診資料

### 用 Document Bundle 建立轉診單

```json
{
  "resourceType": "Bundle",
  "type": "document",
  "identifier": {
    "system": "https://www.skh.org.tw/referral",
    "value": "REF-2024-0215-001"
  },
  "timestamp": "2024-02-15T11:00:00+08:00",
  "entry": [
    {
      "fullUrl": "urn:uuid:comp-ref",
      "resource": {
        "resourceType": "Composition",
        "status": "final",
        "type": {
          "coding": [{ "system": "http://loinc.org", "code": "57133-1", "display": "Referral note" }],
          "text": "轉診單"
        },
        "subject": { "reference": "urn:uuid:pat-chen" },
        "date": "2024-02-15",
        "author": [{ "reference": "urn:uuid:prac-lin", "display": "林醫師" }],
        "title": "轉診單 - 陳美麗 - 新光醫院轉台大醫院",
        "section": [
          {
            "title": "病人基本資料",
            "entry": [{ "reference": "urn:uuid:pat-chen" }]
          },
          {
            "title": "目前診斷",
            "code": { "coding": [{ "system": "http://loinc.org", "code": "29308-4", "display": "Diagnosis" }] },
            "entry": [
              { "reference": "urn:uuid:cond-htn" },
              { "reference": "urn:uuid:cond-predm" }
            ]
          },
          {
            "title": "近期檢驗結果",
            "code": { "coding": [{ "system": "http://loinc.org", "code": "30954-2", "display": "Results" }] },
            "entry": [
              { "reference": "urn:uuid:obs-glucose" },
              { "reference": "urn:uuid:obs-hba1c" },
              { "reference": "urn:uuid:obs-chol" }
            ]
          },
          {
            "title": "目前用藥",
            "code": { "coding": [{ "system": "http://loinc.org", "code": "10160-0", "display": "Medications" }] },
            "entry": [
              { "reference": "urn:uuid:med-amlo" },
              { "reference": "urn:uuid:med-metf" }
            ]
          },
          {
            "title": "轉診目的",
            "text": {
              "status": "generated",
              "div": "<div xmlns='http://www.w3.org/1999/xhtml'><p>病人血壓及血糖控制不佳，空腹血糖 135 mg/dL，HbA1c 6.8%。請安排完整代謝症候群篩檢及內分泌科評估。</p></div>"
            }
          }
        ]
      }
    },
    {
      "fullUrl": "urn:uuid:pat-chen",
      "resource": {
        "resourceType": "Patient",
        "identifier": [
          {
            "use": "official",
            "type": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0203", "code": "NNxxx" }] },
            "system": "http://www.moi.gov.tw/twid",
            "value": "F234567890"
          }
        ],
        "name": [{ "use": "official", "text": "陳美麗" }],
        "gender": "female",
        "birthDate": "1985-08-20"
      }
    },
    {
      "fullUrl": "urn:uuid:prac-lin",
      "resource": {
        "resourceType": "Practitioner",
        "name": [{ "text": "林醫師" }]
      }
    },
    {
      "fullUrl": "urn:uuid:cond-htn",
      "resource": {
        "resourceType": "Condition",
        "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
        "code": {
          "coding": [{ "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "I10", "display": "Essential hypertension" }],
          "text": "高血壓"
        },
        "subject": { "reference": "urn:uuid:pat-chen" }
      }
    },
    {
      "fullUrl": "urn:uuid:cond-predm",
      "resource": {
        "resourceType": "Condition",
        "clinicalStatus": { "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/condition-clinical", "code": "active" }] },
        "code": {
          "coding": [{ "system": "http://hl7.org/fhir/sid/icd-10-cm", "code": "R73.03", "display": "Prediabetes" }],
          "text": "糖尿病前期"
        },
        "subject": { "reference": "urn:uuid:pat-chen" }
      }
    },
    {
      "fullUrl": "urn:uuid:obs-glucose",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "1558-6", "display": "Fasting glucose" }],
          "text": "空腹血糖"
        },
        "subject": { "reference": "urn:uuid:pat-chen" },
        "effectiveDateTime": "2024-02-15",
        "valueQuantity": { "value": 135, "unit": "mg/dL" }
      }
    },
    {
      "fullUrl": "urn:uuid:obs-hba1c",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "4548-4", "display": "HbA1c" }],
          "text": "糖化血色素"
        },
        "subject": { "reference": "urn:uuid:pat-chen" },
        "effectiveDateTime": "2024-02-15",
        "valueQuantity": { "value": 6.8, "unit": "%" }
      }
    },
    {
      "fullUrl": "urn:uuid:obs-chol",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "2093-3", "display": "Cholesterol" }],
          "text": "膽固醇"
        },
        "subject": { "reference": "urn:uuid:pat-chen" },
        "effectiveDateTime": "2024-02-15",
        "valueQuantity": { "value": 220, "unit": "mg/dL" }
      }
    },
    {
      "fullUrl": "urn:uuid:med-amlo",
      "resource": {
        "resourceType": "MedicationRequest",
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": { "text": "Amlodipine 5mg QD" },
        "subject": { "reference": "urn:uuid:pat-chen" }
      }
    },
    {
      "fullUrl": "urn:uuid:med-metf",
      "resource": {
        "resourceType": "MedicationRequest",
        "status": "active",
        "intent": "order",
        "medicationCodeableConcept": { "text": "Metformin 500mg BID" },
        "subject": { "reference": "urn:uuid:pat-chen" }
      }
    }
  ]
}
```

### 轉診單的結構圖

```
Document Bundle（轉診單 REF-2024-0215-001）
│
├── Composition（封面/目錄）
│   ├── section: 病人基本資料 → Patient
│   ├── section: 目前診斷 → Condition x2
│   ├── section: 近期檢驗 → Observation x3
│   ├── section: 目前用藥 → MedicationRequest x2
│   └── section: 轉診目的 → 純文字
│
├── Patient（陳美麗）
├── Practitioner（林醫師）
├── Condition（高血壓）
├── Condition（糖尿病前期）
├── Observation（血糖 135）
├── Observation（HbA1c 6.8%）
├── Observation（膽固醇 220）
├── MedicationRequest（Amlodipine）
└── MedicationRequest（Metformin）
```

---

## 階段二：台大醫院接收並建立新的檢驗

### 台大醫院的完整檢驗項目

| 檢驗項目 | LOINC | 結果 | 單位 | 參考範圍 | 判讀 |
|---------|-------|------|------|---------|------|
| 空腹血糖 | 1558-6 | 130 | mg/dL | 70-100 | 偏高 |
| HbA1c | 4548-4 | 6.9 | % | 4.0-5.6 | 偏高 |
| 總膽固醇 | 2093-3 | 225 | mg/dL | <200 | 偏高 |
| HDL | 2085-9 | 38 | mg/dL | >40 | 偏低 |
| LDL | 2089-1 | 145 | mg/dL | <130 | 偏高 |
| 三酸甘油酯 | 2571-8 | 210 | mg/dL | <150 | 偏高 |
| 肌酸酐 | 2160-0 | 0.9 | mg/dL | 0.5-1.1 | 正常 |
| GOT | 1920-8 | 28 | U/L | 8-38 | 正常 |
| GPT | 1742-6 | 32 | U/L | 4-44 | 正常 |
| 尿酸 | 3084-1 | 7.8 | mg/dL | 2.4-7.0 | 偏高 |

### 用 Transaction Bundle 建立所有 Observation

（為了篇幅，以下示範其中 4 筆關鍵項目的寫法。實際使用時，10 筆全部放入同一個 Bundle。）

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:ntu-glucose",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "1558-6", "display": "Fasting glucose" }],
          "text": "空腹血糖"
        },
        "subject": { "reference": "Patient/1001" },
        "effectiveDateTime": "2024-02-22T08:00:00+08:00",
        "valueQuantity": { "value": 130, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H" }] }],
        "referenceRange": [{ "low": { "value": 70, "unit": "mg/dL" }, "high": { "value": 100, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "fullUrl": "urn:uuid:ntu-hdl",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "2085-9", "display": "HDL Cholesterol" }],
          "text": "高密度脂蛋白 HDL"
        },
        "subject": { "reference": "Patient/1001" },
        "effectiveDateTime": "2024-02-22T08:00:00+08:00",
        "valueQuantity": { "value": 38, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "L", "display": "Low" }] }],
        "referenceRange": [{ "low": { "value": 40, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "fullUrl": "urn:uuid:ntu-tg",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "2571-8", "display": "Triglycerides" }],
          "text": "三酸甘油酯"
        },
        "subject": { "reference": "Patient/1001" },
        "effectiveDateTime": "2024-02-22T08:00:00+08:00",
        "valueQuantity": { "value": 210, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H" }] }],
        "referenceRange": [{ "high": { "value": 150, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    },
    {
      "fullUrl": "urn:uuid:ntu-uric",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/observation-category", "code": "laboratory" }] }],
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "3084-1", "display": "Uric acid" }],
          "text": "尿酸"
        },
        "subject": { "reference": "Patient/1001" },
        "effectiveDateTime": "2024-02-22T08:00:00+08:00",
        "valueQuantity": { "value": 7.8, "unit": "mg/dL", "system": "http://unitsofmeasure.org", "code": "mg/dL" },
        "interpretation": [{ "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation", "code": "H" }] }],
        "referenceRange": [{ "low": { "value": 2.4, "unit": "mg/dL" }, "high": { "value": 7.0, "unit": "mg/dL" } }]
      },
      "request": { "method": "POST", "url": "Observation" }
    }
  ]
}
```

---

## 階段三：台大醫院產出 DiagnosticReport

建立所有 Observation 後，記下它們的 ID，然後建立 DiagnosticReport：

```json
{
  "resourceType": "DiagnosticReport",
  "meta": {
    "profile": ["https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/DiagnosticReport-twcore"]
  },
  "status": "final",
  "category": [
    {
      "coding": [{ "system": "http://terminology.hl7.org/CodeSystem/v2-0074", "code": "LAB", "display": "Laboratory" }]
    }
  ],
  "code": {
    "coding": [{ "system": "http://loinc.org", "code": "24323-8", "display": "Comprehensive metabolic panel" }],
    "text": "代謝症候群篩檢套組"
  },
  "subject": {
    "reference": "Patient/1001",
    "display": "陳美麗"
  },
  "effectiveDateTime": "2024-02-22T08:00:00+08:00",
  "issued": "2024-02-22T16:00:00+08:00",
  "performer": [
    {
      "reference": "Organization/台大醫院的ID",
      "display": "臺大醫院檢驗醫學部"
    }
  ],
  "result": [
    { "reference": "Observation/ntu-glucose的ID", "display": "空腹血糖 130 mg/dL (H)" },
    { "reference": "Observation/ntu-hba1c的ID", "display": "HbA1c 6.9% (H)" },
    { "reference": "Observation/ntu-chol的ID", "display": "總膽固醇 225 mg/dL (H)" },
    { "reference": "Observation/ntu-hdl的ID", "display": "HDL 38 mg/dL (L)" },
    { "reference": "Observation/ntu-ldl的ID", "display": "LDL 145 mg/dL (H)" },
    { "reference": "Observation/ntu-tg的ID", "display": "三酸甘油酯 210 mg/dL (H)" },
    { "reference": "Observation/ntu-cr的ID", "display": "肌酸酐 0.9 mg/dL (N)" },
    { "reference": "Observation/ntu-got的ID", "display": "GOT 28 U/L (N)" },
    { "reference": "Observation/ntu-gpt的ID", "display": "GPT 32 U/L (N)" },
    { "reference": "Observation/ntu-uric的ID", "display": "尿酸 7.8 mg/dL (H)" }
  ],
  "conclusion": "代謝症候群篩檢結果：血糖偏高（疑似糖尿病前期），血脂異常（高膽固醇、高三酸甘油酯、低HDL），尿酸偏高。肝腎功能正常。建議內分泌科追蹤治療。"
}
```

### DiagnosticReport 的關係圖

```
DiagnosticReport（代謝症候群篩檢）
├── result[0] → Observation（空腹血糖 130 H）
├── result[1] → Observation（HbA1c 6.9% H）
├── result[2] → Observation（膽固醇 225 H）
├── result[3] → Observation（HDL 38 L）
├── result[4] → Observation（LDL 145 H）
├── result[5] → Observation（三酸甘油酯 210 H）
├── result[6] → Observation（肌酸酐 0.9 N）
├── result[7] → Observation（GOT 28 N）
├── result[8] → Observation（GPT 32 N）
└── result[9] → Observation（尿酸 7.8 H）
     |
     ↓ subject
Patient（陳美麗）
```

---

## 階段四：查詢和比較兩次檢驗

### 查詢：同一個檢驗項目的歷史趨勢

空腹血糖的變化：
```
GET {{base_url}}/Observation?patient=Patient/1001&code=1558-6&_sort=date&_format=json
```

預期結果：
```
2024-02-15  空腹血糖 = 135 mg/dL（新光醫院）
2024-02-22  空腹血糖 = 130 mg/dL（台大醫院）
```

HbA1c 的變化：
```
GET {{base_url}}/Observation?patient=Patient/1001&code=4548-4&_sort=date&_format=json
```

### 查詢：某份 DiagnosticReport 的所有結果

```
GET {{base_url}}/DiagnosticReport?patient=Patient/1001&_include=DiagnosticReport:result&_format=json
```

這會一次回傳 DiagnosticReport 和它包含的所有 Observation。

### 查詢：所有異常的檢驗結果

```
GET {{base_url}}/Observation?patient=Patient/1001&category=laboratory&_format=json
```

然後在結果中篩選 `interpretation.coding.code` 為 `H` 或 `L` 的項目。

---

## 跨院交換的流程總結

```
新光醫院                              台大醫院
    |                                    |
    |  1. 產出 Document Bundle（轉診單）  |
    |  ─────────────────────────────→    |
    |                                    |  2. 解析轉診資料
    |                                    |  3. 建立新的 Encounter
    |                                    |  4. 完成檢驗
    |                                    |  5. 建立 Observation x N
    |                                    |  6. 建立 DiagnosticReport
    |                                    |
    |  7. 回傳 DiagnosticReport Bundle   |
    |  ←─────────────────────────────    |
    |                                    |
    |  8. 匯入檢驗結果                   |
    |  9. 醫師可以看到完整報告            |
```

**FHIR 讓這個流程標準化：不管是哪間醫院，格式都一樣，系統可以自動處理。**

---

## 本課重點整理

1. **Document Bundle** 是跨院交換的標準格式（轉診單、出院摘要）
2. **DiagnosticReport** 是檢驗報告的「封面」，用 `result` 連結所有 Observation
3. 同一個病人在不同醫院的檢驗，用相同的 **LOINC 代碼**就能比較和追蹤趨勢
4. `_include=DiagnosticReport:result` 可以一次帶出報告和所有檢驗結果
5. 跨院交換的核心價值：**標準格式 + 標準代碼 = 系統可以自動處理**

---

> 下一課：第 23 課 — FHIR 在台灣醫療體系的未來發展（最終課）
