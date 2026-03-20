---
title: "第 11 課：Bundle 打包多筆資料"
weight: 11
---

## 為什麼需要 Bundle？

到目前為止，我們都是一次處理一筆資料：
- POST 一個 Patient
- POST 一個 Observation
- POST 一個 MedicationRequest

但在真實情境中，你常常需要**一次處理很多筆資料**：

- 一次門診：病人資料 + 診斷 + 處方 + 檢驗，全部一起送
- 匯出整份病歷：幾十筆資料打包成一份
- 系統間資料交換：一批資料一起傳

**Bundle 就是把多個 Resource 打包在一起的「容器」。**

---

## 生活比喻

| 單筆資料 | Bundle |
|---------|--------|
| 一封信 | 一個包裹（裡面裝很多封信） |
| 一道菜 | 一個便當（裡面有好幾道菜） |
| 一張表格 | 一本資料夾（裡面夾很多張表格） |

---

## Bundle 的基本結構

```json
{
  "resourceType": "Bundle",
  "type": "這個 Bundle 的類型",
  "entry": [
    {
      "resource": { 第一個 Resource },
      "request": { 要對這個 Resource 做什麼操作 }
    },
    {
      "resource": { 第二個 Resource },
      "request": { 要對這個 Resource 做什麼操作 }
    }
  ]
}
```

### 關鍵欄位

| 欄位 | 說明 |
|------|------|
| `resourceType` | 固定是 `"Bundle"` |
| `type` | Bundle 的類型（下面會詳細說明） |
| `entry` | 陣列，裡面放每一筆 Resource |
| `entry[].resource` | 實際的 Resource 內容 |
| `entry[].request` | 這筆資料要做什麼操作（POST、PUT、DELETE） |

---

## Bundle 的類型

FHIR 定義了好幾種 Bundle 類型，最常用的有四種：

### 1. searchset（搜尋結果）

你之前用 GET 搜尋時，伺服器回傳的就是這種 Bundle。

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 150,
  "entry": [
    { "resource": { "resourceType": "Patient", ... } },
    { "resource": { "resourceType": "Patient", ... } }
  ]
}
```

**你不需要自己建立 searchset**，這是伺服器自動產生的。

### 2. transaction（交易）— 最常用！

一次送出多筆操作，**全部成功或全部失敗**（像銀行轉帳一樣）。

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "resource": { ... },
      "request": {
        "method": "POST",
        "url": "Patient"
      }
    },
    {
      "resource": { ... },
      "request": {
        "method": "POST",
        "url": "Observation"
      }
    }
  ]
}
```

特色：
- 要嘛全部成功，要嘛全部失敗（原子性）
- 如果其中一筆失敗，已經處理的都會被復原

### 3. batch（批次）

跟 transaction 類似，但**每筆獨立處理**。

```json
{
  "resourceType": "Bundle",
  "type": "batch",
  "entry": [...]
}
```

特色：
- 每筆操作獨立，一筆失敗不影響其他筆
- 回傳結果會逐一告訴你每筆的成功或失敗

### 4. document（文件）

把一組 Resource 包裝成一份「文件」，像是出院摘要、轉診單。

```json
{
  "resourceType": "Bundle",
  "type": "document",
  "entry": [
    { "resource": { "resourceType": "Composition", ... } },
    { "resource": { "resourceType": "Patient", ... } },
    { "resource": { "resourceType": "Condition", ... } }
  ]
}
```

特色：
- 第一個 entry 必須是 `Composition`（目錄頁）
- 代表一份完整的臨床文件

---

## 實作：用 Transaction Bundle 一次建立多筆資料

### 情境

新病人「林美玲」來看診，我們要一次建立：
1. 病人資料（Patient）
2. 體溫量測（Observation）
3. 處方（MedicationRequest）

### 步驟

1. 動作選 **POST**
2. 網址（注意：不是 `/Patient`，而是直接送到根目錄）：
   ```
   {{base_url}}
   ```
3. Headers：`Content-Type: application/fhir+json`
4. Body：

```json
{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:patient-1",
      "resource": {
        "resourceType": "Patient",
        "name": [
          {
            "use": "official",
            "text": "林美玲",
            "family": "林",
            "given": ["美玲"]
          }
        ],
        "gender": "female",
        "birthDate": "1988-03-22",
        "telecom": [
          {
            "system": "phone",
            "value": "0922-333-444",
            "use": "mobile"
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "Patient"
      }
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
                "code": "vital-signs",
                "display": "Vital Signs"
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
          "reference": "urn:uuid:patient-1"
        },
        "effectiveDateTime": "2024-01-20T09:00:00+08:00",
        "valueQuantity": {
          "value": 38.2,
          "unit": "°C",
          "system": "http://unitsofmeasure.org",
          "code": "Cel"
        }
      },
      "request": {
        "method": "POST",
        "url": "Observation"
      }
    },
    {
      "fullUrl": "urn:uuid:medrq-1",
      "resource": {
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
          "reference": "urn:uuid:patient-1"
        },
        "authoredOn": "2024-01-20",
        "dosageInstruction": [
          {
            "text": "每日三次，每次一顆，飯後口服"
          }
        ]
      },
      "request": {
        "method": "POST",
        "url": "MedicationRequest"
      }
    }
  ]
}
```

5. 點 **Send**

### 關鍵觀念：urn:uuid 臨時 ID

注意到這行了嗎？
```json
"fullUrl": "urn:uuid:patient-1"
```

因為 Patient 還沒建立，還沒有真正的 ID。所以我們給它一個**臨時 ID**（`urn:uuid:patient-1`）。

然後在 Observation 和 MedicationRequest 裡面，就可以用這個臨時 ID 來參照：
```json
"subject": {
  "reference": "urn:uuid:patient-1"
}
```

伺服器處理時，會自動把臨時 ID 替換成真正的 ID。

### 觀察回應

成功後，伺服器會回傳一個 `transaction-response` 類型的 Bundle：

```json
{
  "resourceType": "Bundle",
  "type": "transaction-response",
  "entry": [
    {
      "response": {
        "status": "201 Created",
        "location": "Patient/9876543/_history/1"
      }
    },
    {
      "response": {
        "status": "201 Created",
        "location": "Observation/9876544/_history/1"
      }
    },
    {
      "response": {
        "status": "201 Created",
        "location": "MedicationRequest/9876545/_history/1"
      }
    }
  ]
}
```

三筆都 201 Created = 全部建立成功！

---

## Transaction vs Batch 的差別

| | Transaction | Batch |
|---|------------|-------|
| 失敗處理 | 一筆失敗 → 全部取消 | 一筆失敗 → 其他繼續 |
| 適用場景 | 資料有關聯性，必須一起成功 | 資料互相獨立 |
| 比喻 | 銀行轉帳（轉出和轉入必須一起成功） | 寄多封信（一封寄丟不影響其他） |

---

## 本課重點整理

1. **Bundle** 是把多個 Resource 打包在一起的容器
2. 常用類型：**searchset**（搜尋結果）、**transaction**（交易）、**batch**（批次）、**document**（文件）
3. Transaction 是「全有或全無」— 全部成功或全部失敗
4. 用 `urn:uuid:` 作為臨時 ID，讓 Bundle 內的 Resource 互相參照
5. Transaction Bundle 送到伺服器的根目錄（不是特定 Resource 路徑）

---

## 練習

1. 建立一個 Transaction Bundle，一次新增一個 Patient 和兩個 Observation
2. 確認 `urn:uuid` 參照機制正確運作
3. 用 GET 驗證三筆資料都成功建立
4. 試試把 Bundle type 改成 `batch`，觀察差異

---

> 下一課：第 12 課 — Reference：資源之間的關聯
