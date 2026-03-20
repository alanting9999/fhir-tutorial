---
title: "第 04 課：什麼是 JSON？"
weight: 4
---

## 為什麼要學 JSON？

FHIR 的資料主要用兩種格式傳輸：
1. **JSON**（最常用，我們主要學這個）
2. XML（比較舊，但有些系統還在用）

你可以把 JSON 想成一種「資料的寫法」。就像你可以用「表格」或「條列」來整理資料，JSON 就是電腦世界裡整理資料的一種寫法。

---

## JSON 長什麼樣子？

先看一個最簡單的例子 —— 用 JSON 描述一個人：

```json
{
  "name": "王小明",
  "age": 35,
  "gender": "male",
  "isMarried": true
}
```

是不是很直覺？就是一堆 **「名稱: 值」** 的配對。

---

## JSON 的基本規則（只有 6 個）

### 規則 1：用大括號 `{ }` 包住一組資料

```json
{
  "name": "王小明"
}
```

大括號 = 「這是一組資料的開始和結束」

### 規則 2：資料是「鍵: 值」的配對

```json
{
  "鍵（欄位名稱）": "值（欄位內容）"
}
```

- 左邊的叫 **鍵（key）**，就是欄位名稱
- 右邊的叫 **值（value）**，就是欄位內容
- 中間用 **冒號 :** 隔開

### 規則 3：多筆資料用逗號 `,` 分隔

```json
{
  "name": "王小明",
  "age": 35,
  "gender": "male"
}
```

注意：**最後一筆不加逗號**

### 規則 4：文字要用雙引號 `" "` 包起來

```json
{
  "name": "王小明",
  "city": "台北市"
}
```

### 規則 5：數字和布林值不用引號

```json
{
  "age": 35,
  "isMarried": true,
  "childrenCount": 2
}
```

- 數字直接寫：`35`
- 布林值（對/錯）：`true` 或 `false`

### 規則 6：可以用方括號 `[ ]` 表示「多個值」（陣列）

```json
{
  "name": "王小明",
  "hobbies": ["看電影", "打籃球", "旅遊"]
}
```

方括號 = 「這裡有好幾個值」

---

## JSON 可以「套娃」— 裡面再放一組資料

```json
{
  "name": "王小明",
  "address": {
    "city": "台北市",
    "district": "信義區",
    "line": "松仁路 100 號"
  }
}
```

看到了嗎？`address` 的值不是一個簡單的文字，而是「另一組大括號包起來的資料」。

這就像表格裡面又有一個小表格。

---

## 實際的 FHIR Patient JSON 長這樣

現在讓我們看一個真正的 FHIR Patient Resource：

```json
{
  "resourceType": "Patient",
  "id": "pat-001",
  "name": [
    {
      "use": "official",
      "family": "王",
      "given": ["小明"]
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
      "city": "台北市",
      "district": "信義區",
      "line": ["松仁路 100 號"]
    }
  ]
}
```

### 逐行解讀

| 行 | 說明 |
|----|------|
| `"resourceType": "Patient"` | 告訴系統：這是一個 Patient 資源 |
| `"id": "pat-001"` | 這筆資料的唯一編號 |
| `"name": [...]` | 姓名（用陣列，因為可以有多個名字） |
| `"use": "official"` | 這是正式名稱 |
| `"family": "王"` | 姓氏 |
| `"given": ["小明"]` | 名字 |
| `"gender": "male"` | 性別：男 |
| `"birthDate": "1990-05-15"` | 生日 |
| `"telecom": [...]` | 聯絡方式（可以有多組） |
| `"system": "phone"` | 類型是電話 |
| `"value": "0912-345-678"` | 電話號碼 |
| `"use": "mobile"` | 手機 |
| `"address": [...]` | 地址（可以有多組） |

---

## 再看一個 Observation 的 JSON

一筆「血糖檢驗結果」：

```json
{
  "resourceType": "Observation",
  "id": "obs-001",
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
    "reference": "Patient/pat-001",
    "display": "王小明"
  },
  "effectiveDateTime": "2024-01-15T10:30:00+08:00",
  "valueQuantity": {
    "value": 126,
    "unit": "mg/dL",
    "system": "http://unitsofmeasure.org",
    "code": "mg/dL"
  },
  "interpretation": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/v3-ObservationInterpretation",
          "code": "H",
          "display": "High"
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

### 重點解讀

| 部分 | 意思 |
|------|------|
| `"status": "final"` | 這筆檢驗已經確認了 |
| `"category"` 裡的 `"laboratory"` | 這是一筆「實驗室檢驗」 |
| `"code"` 裡的 `"15074-8"` | LOINC 代碼，代表血糖 |
| `"subject"` 裡的 `"Patient/pat-001"` | 這是王小明（pat-001）的檢驗 |
| `"valueQuantity"` 的 `126 mg/dL` | 血糖值是 126 mg/dL |
| `"interpretation"` 的 `"H"` | 判讀為偏高 |
| `"referenceRange"` 的 `70-100` | 正常範圍是 70-100 mg/dL |

---

## coding 是什麼？為什麼到處都有？

你會發現很多地方都有這樣的結構：

```json
{
  "coding": [
    {
      "system": "某個代碼系統的網址",
      "code": "代碼",
      "display": "人看得懂的名稱"
    }
  ]
}
```

這是 FHIR 的 **CodeableConcept（可編碼概念）**：

- **system**：這個代碼來自哪個標準？（像是 LOINC、ICD-10、SNOMED CT）
- **code**：代碼本身
- **display**：人看得懂的說明

為什麼要這樣？因為同一個東西在不同標準裡有不同代碼，所以要標明「這個代碼是哪個系統的」。

---

## 本課重點整理

1. **JSON** 是一種資料格式，用「鍵: 值」配對來組織資料
2. 基本規則只有 6 個：大括號、鍵值配對、逗號、雙引號、數字不用引號、方括號
3. JSON 可以「套娃」（資料裡面再包資料）
4. FHIR 的每個 Resource 都是一個 JSON 文件
5. `coding` 結構在 FHIR 裡非常常見，用來標準化代碼

---

## 練習：試著閱讀以下 JSON

不用寫程式，只要「看懂」就好：

```json
{
  "resourceType": "Patient",
  "id": "pat-tw-001",
  "name": [
    {
      "use": "official",
      "text": "陳美麗"
    }
  ],
  "gender": "female",
  "birthDate": "1985-08-20",
  "telecom": [
    {
      "system": "phone",
      "value": "02-2345-6789",
      "use": "home"
    }
  ]
}
```

問題：
1. 這個病人叫什麼名字？
2. 性別是？
3. 生日是？
4. 聯絡電話是什麼？是手機還是家裡電話？

（答案：陳美麗、女性、1985年8月20日、02-2345-6789、家裡電話）

---

> 下一課：第 05 課 — 認識 API 和 RESTful：用「網址」存取資料
