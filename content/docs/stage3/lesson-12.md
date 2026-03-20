---
title: "第 12 課：Reference 資源之間的關聯"
weight: 12
---

## 為什麼 Resource 之間需要關聯？

醫療資料不是孤立的。一筆檢驗結果必須知道「這是誰的」，一張處方必須知道「開給誰的」、「誰開的」。

**Reference（參照）就是 FHIR 中 Resource 之間「指向」彼此的方式。**

---

## 生活比喻

想像你在看一份文件，裡面寫著：

> 「詳情請見附件三」

你不需要把附件三的內容全部抄在這裡，只要給一個「指標」告訴讀者去哪裡找。

Reference 就是 FHIR 的「詳情請見附件三」。

---

## Reference 的基本結構

```json
{
  "subject": {
    "reference": "Patient/123",
    "display": "王小明"
  }
}
```

| 欄位 | 說明 | 必填？ |
|------|------|--------|
| `reference` | 指向的 Resource 路徑 | 最重要 |
| `display` | 人看得懂的描述 | 選填但建議填 |
| `type` | Resource 類型 | 通常不用填（從 reference 就看得出來） |
| `identifier` | 用識別碼參照（不用 ID） | 進階用法 |

---

## Reference 的三種寫法

### 1. 相對參照（最常用）

```json
{
  "reference": "Patient/123"
}
```

意思：在同一台伺服器上，找 Patient 類型、ID 為 123 的 Resource。

格式：`Resource類型/ID`

### 2. 絕對參照

```json
{
  "reference": "https://hospital-a.example.com/fhir/Patient/123"
}
```

意思：在「另一台」伺服器上的 Patient。

適用場景：跨醫院、跨系統的資料交換。

### 3. 臨時參照（Bundle 內部使用）

```json
{
  "reference": "urn:uuid:patient-1"
}
```

意思：在同一個 Bundle 裡面，找 fullUrl 為 `urn:uuid:patient-1` 的那筆 Resource。

上一課的 Transaction Bundle 就是用這種方式。

---

## 常見的 Reference 關係

### 以 Observation 為例

一筆 Observation 通常會參照好幾個其他 Resource：

```json
{
  "resourceType": "Observation",
  "id": "obs-001",

  "subject": {
    "reference": "Patient/123",
    "display": "王小明"
  },

  "encounter": {
    "reference": "Encounter/456",
    "display": "2024-01-15 門診"
  },

  "performer": [
    {
      "reference": "Practitioner/789",
      "display": "陳醫師"
    }
  ]
}
```

| 參照欄位 | 指向 | 意思 |
|---------|------|------|
| `subject` | Patient/123 | 這筆檢驗是「王小明」的 |
| `encounter` | Encounter/456 | 這筆檢驗是在「那次門診」做的 |
| `performer` | Practitioner/789 | 這筆檢驗是由「陳醫師」執行的 |

### 關係圖

```
                    Practitioner（陳醫師）
                         ↑ performer
                         |
Patient（王小明） ←subject── Observation（血糖 126）
                         |
                         ↓ encounter
                    Encounter（2024/01/15 門診）
```

---

## 不同 Resource 的常見 Reference 欄位

### Patient

Patient 通常**被別人參照**，自己很少參照其他 Resource。

### Observation

| 欄位 | 指向 | 說明 |
|------|------|------|
| `subject` | Patient | 這個觀察屬於哪個病人 |
| `encounter` | Encounter | 哪次就醫做的 |
| `performer` | Practitioner | 誰做的/誰判讀的 |
| `basedOn` | ServiceRequest | 根據哪個醫令 |

### MedicationRequest

| 欄位 | 指向 | 說明 |
|------|------|------|
| `subject` | Patient | 開給哪個病人 |
| `encounter` | Encounter | 哪次就醫開的 |
| `requester` | Practitioner | 哪個醫生開的 |
| `recorder` | Practitioner | 誰記錄的 |

### Encounter

| 欄位 | 指向 | 說明 |
|------|------|------|
| `subject` | Patient | 哪個病人來看診 |
| `participant` | Practitioner | 看診的醫師 |
| `serviceProvider` | Organization | 哪間醫院/科別 |

### Condition

| 欄位 | 指向 | 說明 |
|------|------|------|
| `subject` | Patient | 哪個病人的診斷 |
| `encounter` | Encounter | 哪次就醫診斷的 |
| `asserter` | Practitioner | 誰下的診斷 |

---

## 實作：建立有完整 Reference 關係的資料

用 Transaction Bundle 一次建立完整的看診紀錄：

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:pat-1",
      "resource": {
        "resourceType": "Patient",
        "name": [{ "text": "張大華" }],
        "gender": "male",
        "birthDate": "1975-11-08"
      },
      "request": { "method": "POST", "url": "Patient" }
    },
    {
      "fullUrl": "urn:uuid:prac-1",
      "resource": {
        "resourceType": "Practitioner",
        "name": [{ "text": "李醫師" }],
        "qualification": [
          {
            "code": {
              "coding": [
                {
                  "system": "http://terminology.hl7.org/CodeSystem/v2-0360",
                  "code": "MD",
                  "display": "Doctor of Medicine"
                }
              ]
            }
          }
        ]
      },
      "request": { "method": "POST", "url": "Practitioner" }
    },
    {
      "fullUrl": "urn:uuid:enc-1",
      "resource": {
        "resourceType": "Encounter",
        "status": "finished",
        "class": {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ActCode",
          "code": "AMB",
          "display": "ambulatory"
        },
        "subject": {
          "reference": "urn:uuid:pat-1",
          "display": "張大華"
        },
        "participant": [
          {
            "individual": {
              "reference": "urn:uuid:prac-1",
              "display": "李醫師"
            }
          }
        ],
        "period": {
          "start": "2024-01-20T09:00:00+08:00",
          "end": "2024-01-20T09:30:00+08:00"
        }
      },
      "request": { "method": "POST", "url": "Encounter" }
    },
    {
      "fullUrl": "urn:uuid:cond-1",
      "resource": {
        "resourceType": "Condition",
        "clinicalStatus": {
          "coding": [
            {
              "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
              "code": "active"
            }
          ]
        },
        "code": {
          "coding": [
            {
              "system": "http://hl7.org/fhir/sid/icd-10-cm",
              "code": "J06.9",
              "display": "Acute upper respiratory infection, unspecified"
            }
          ],
          "text": "急性上呼吸道感染（感冒）"
        },
        "subject": {
          "reference": "urn:uuid:pat-1"
        },
        "encounter": {
          "reference": "urn:uuid:enc-1"
        }
      },
      "request": { "method": "POST", "url": "Condition" }
    },
    {
      "fullUrl": "urn:uuid:obs-1",
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "category": [
          {
            "coding": [
              {
                "system": "http://terminology.hl7.org/CodeSystem/observation-category",
                "code": "vital-signs"
              }
            ]
          }
        ],
        "code": {
          "coding": [
            {
              "system": "http://loinc.org",
              "code": "8310-5",
              "display": "Body temperature"
            }
          ],
          "text": "體溫"
        },
        "subject": {
          "reference": "urn:uuid:pat-1"
        },
        "encounter": {
          "reference": "urn:uuid:enc-1"
        },
        "performer": [
          {
            "reference": "urn:uuid:prac-1"
          }
        ],
        "valueQuantity": {
          "value": 38.5,
          "unit": "°C",
          "system": "http://unitsofmeasure.org",
          "code": "Cel"
        }
      },
      "request": { "method": "POST", "url": "Observation" }
    }
  ]
}
```

### 這個 Bundle 建立了什麼？

```
Patient（張大華）
    ↑ subject
    |
Encounter（2024/01/20 門診）──participant──→ Practitioner（李醫師）
    ↑ encounter                                    ↑ performer
    |                                              |
    ├── Condition（感冒 J06.9）                     |
    |                                              |
    └── Observation（體溫 38.5°C）─────────────────┘
```

**一次 POST 就建立了 5 筆互相關聯的 Resource！**

---

## 用 _include 和 _revinclude 追蹤 Reference

### 順著 Reference 找（_include）

```
GET {{base_url}}/Observation?patient={ID}&_include=Observation:encounter&_format=json
```

搜尋 Observation，順便帶出它參照的 Encounter。

### 逆著 Reference 找（_revinclude）

```
GET {{base_url}}/Patient?_id={ID}&_revinclude=Observation:patient&_revinclude=Condition:patient&_format=json
```

搜尋 Patient，順便帶出所有參照到這個 Patient 的 Observation 和 Condition。

---

## 本課重點整理

1. **Reference** 是 Resource 之間的「指標」，格式為 `Resource類型/ID`
2. 三種寫法：**相對參照**、**絕對參照**、**臨時參照**（urn:uuid）
3. 常見的參照欄位：`subject`（病人）、`encounter`（就醫事件）、`performer`（執行者）
4. 透過 Reference，可以建立完整的醫療紀錄關聯網
5. 用 `_include` / `_revinclude` 在搜尋時追蹤 Reference 關係

---

> 下一課：第 13 課 — CodeSystem 與 ValueSet：標準代碼系統
