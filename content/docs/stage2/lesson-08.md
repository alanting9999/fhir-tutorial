---
title: "第 08 課：用 Postman 上傳資料（POST）"
weight: 8
---

## POST 是什麼？

POST 就是「新增」。你對伺服器說：「我有一筆新資料，請幫我存起來。」

跟 GET 不同的是，POST 需要你在請求中**附上資料**（放在 Body 裡面）。

---

## 實作一：新增一個病人

### 步驟

1. Postman 動作選 **POST**
2. 網址輸入：
   ```
   {{base_url}}/Patient
   ```
   （注意：POST 不需要指定 ID，伺服器會自動給一個）

3. 設定 Headers：
   - 點 **Headers** 頁籤
   - 新增一行：
     | Key | Value |
     |-----|-------|
     | Content-Type | application/fhir+json |

4. 設定 Body：
   - 點 **Body** 頁籤
   - 選擇 **raw**
   - 右邊的下拉選單選 **JSON**
   - 在文字框中貼上以下 JSON：

```json
{
  "resourceType": "Patient",
  "name": [
    {
      "use": "official",
      "family": "王",
      "given": ["小明"],
      "text": "王小明"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "telecom": [
    {
      "system": "phone",
      "value": "0912-345-678",
      "use": "mobile"
    },
    {
      "system": "email",
      "value": "xiaoming@example.com"
    }
  ],
  "address": [
    {
      "use": "home",
      "text": "台北市信義區松仁路100號",
      "city": "台北市",
      "district": "信義區",
      "line": ["松仁路100號"]
    }
  ]
}
```

5. 點 **Send**

### 觀察回應

如果成功，你會看到：
- **狀態碼：201 Created**（新增成功）
- 回應的 JSON 裡面多了 `id` 和 `meta` 欄位

```json
{
  "resourceType": "Patient",
  "id": "4735281",            ← 伺服器自動給的 ID！
  "meta": {
    "versionId": "1",         ← 版本號（第一版）
    "lastUpdated": "2024-01-15T10:30:00.000+00:00"  ← 建立時間
  },
  "name": [
    {
      "use": "official",
      "family": "王",
      "given": ["小明"],
      "text": "王小明"
    }
  ],
  ...
}
```

**記下那個 `id`！** 之後的練習會用到。

---

## 實作二：驗證你新增的病人

用 GET 來確認資料真的存進去了：

1. 動作選 **GET**
2. 網址輸入（把 ID 換成你剛才拿到的）：
   ```
   {{base_url}}/Patient/4735281
   ```
3. 點 **Send**

你應該會看到你剛剛建立的王小明的資料。

也可以用名字搜尋：
```
{{base_url}}/Patient?name=王小明&_format=json
```

---

## 實作三：新增一筆 Observation（檢驗結果）

現在幫王小明新增一筆血糖檢驗結果：

1. 動作選 **POST**
2. 網址：`{{base_url}}/Observation`
3. Headers：`Content-Type: application/fhir+json`
4. Body（raw / JSON）：

```json
{
  "resourceType": "Observation",
  "status": "final",
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/observation-category",
          "code": "laboratory",
          "display": "Laboratory"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://loinc.org",
        "code": "15074-8",
        "display": "Glucose [Moles/volume] in Blood"
      }
    ],
    "text": "血糖"
  },
  "subject": {
    "reference": "Patient/4735281",
    "display": "王小明"
  },
  "effectiveDateTime": "2024-01-15T10:30:00+08:00",
  "valueQuantity": {
    "value": 95,
    "unit": "mg/dL",
    "system": "http://unitsofmeasure.org",
    "code": "mg/dL"
  },
  "interpretation": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
          "code": "N",
          "display": "Normal"
        }
      ]
    }
  ],
  "referenceRange": [
    {
      "low": {
        "value": 70,
        "unit": "mg/dL"
      },
      "high": {
        "value": 100,
        "unit": "mg/dL"
      }
    }
  ]
}
```

**重要：把 `"reference": "Patient/4735281"` 裡的 ID 換成你實際建立的病人 ID！**

5. 點 **Send**
6. 確認回傳 **201 Created**

---

## 實作四：新增一筆 MedicationRequest（處方）

幫王小明開一張藥單：

1. 動作選 **POST**
2. 網址：`{{base_url}}/MedicationRequest`
3. Headers：`Content-Type: application/fhir+json`
4. Body：

```json
{
  "resourceType": "MedicationRequest",
  "status": "active",
  "intent": "order",
  "medicationCodeableConcept": {
    "coding": [
      {
        "system": "http://www.nlm.nih.gov/research/umls/rxnorm",
        "code": "161",
        "display": "Acetaminophen"
      }
    ],
    "text": "普拿疼 (Acetaminophen)"
  },
  "subject": {
    "reference": "Patient/4735281",
    "display": "王小明"
  },
  "authoredOn": "2024-01-15",
  "dosageInstruction": [
    {
      "text": "每日三次，每次一顆，飯後口服",
      "timing": {
        "repeat": {
          "frequency": 3,
          "period": 1,
          "periodUnit": "d"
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
            "value": 500,
            "unit": "mg",
            "system": "http://unitsofmeasure.org",
            "code": "mg"
          }
        }
      ]
    }
  ]
}
```

**同樣記得把 Patient ID 換成你自己的！**

---

## 常見錯誤和解決方法

### 錯誤 1：400 Bad Request

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "error",
      "diagnostics": "..."
    }
  ]
}
```

**原因：** 你送出的 JSON 格式有錯。
**解決：**
- 檢查 JSON 有沒有多餘的逗號或少了逗號
- 檢查大括號、方括號有沒有配對
- 確認 `resourceType` 拼寫正確

### 錯誤 2：415 Unsupported Media Type

**原因：** 沒有設定 Content-Type。
**解決：** 在 Headers 加上 `Content-Type: application/fhir+json`

### 錯誤 3：422 Unprocessable Entity

**原因：** JSON 格式對了，但內容不合 FHIR 規範。
**解決：** 看 `diagnostics` 欄位的說明，通常會告訴你哪裡有問題。

---

## 小技巧：用 Postman 驗證 JSON 格式

在 Body 裡面輸入 JSON 時，Postman 會自動幫你檢查格式：
- 如果 JSON 格式有錯，底部會顯示紅色警告
- 可以按 **Ctrl + B** 自動格式化（美化排版）

---

## 本課重點整理

1. **POST** 用來新增資料，網址只需要到 Resource 類型（不用指定 ID）
2. POST 需要在 **Body** 裡面放 JSON 資料
3. 需要設定 **Content-Type: application/fhir+json** Header
4. 成功會回傳 **201 Created** 和伺服器分配的 ID
5. Reference 欄位用來關聯其他 Resource（如 `"Patient/4735281"`）

---

## 練習清單

請按順序完成：

1. POST 一個新的 Patient → 記下 ID
2. GET 確認 Patient 建立成功
3. POST 一個新的 Observation，關聯到你的 Patient → 記下 ID
4. POST 一個新的 MedicationRequest，關聯到你的 Patient → 記下 ID
5. GET 查詢你的 Patient 的所有 Observation
6. GET 查詢你的 Patient 的所有 MedicationRequest

把這些請求都存到你的「FHIR 學習」Collection 裡。

---

> 下一課：第 09 課 — 修改和刪除資料（PUT / DELETE）
