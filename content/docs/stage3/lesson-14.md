---
title: "第 14 課：Extension 自定義擴充欄位"
weight: 14
---

## 為什麼需要 Extension？

FHIR 的標準 Resource 已經定義了很多欄位，但不可能涵蓋全世界所有情境。

### 問題範例

台灣的 Patient 需要記錄「身分證字號」。
FHIR 標準有 `identifier` 欄位可以用，但如果你需要記錄一些 FHIR 標準完全沒有的欄位呢？

例如：
- 台灣的「健保身分」（一般保險、福保、榮民...）
- 原住民族別
- 某醫院特有的內部分類

**Extension 就是讓你「自己加欄位」的機制。**

---

## 生活比喻

想像你買了一個標準的書架（FHIR Resource）：

- 書架原本有 5 層（標準欄位）
- 但你需要第 6 層來放特殊的東西
- Extension 就是你「自己加裝的第 6 層」

重點是：
- 你加的這一層有**固定的安裝方式**（不能亂接）
- 你要**標明**這層是你自己加的（讓別人知道這不是原裝的）

---

## Extension 的基本結構

```json
{
  "url": "這個 Extension 的唯一識別網址",
  "valueXxx": "值"
}
```

| 欄位 | 說明 |
|------|------|
| `url` | 這個 Extension 的「定義」在哪裡（唯一識別） |
| `valueXxx` | 這個 Extension 的值（Xxx 代表資料類型） |

### value 的資料類型

`valueXxx` 的 `Xxx` 取決於這個 Extension 要存什麼類型的資料：

| 類型 | 欄位名稱 | 範例 |
|------|---------|------|
| 字串 | `valueString` | `"valueString": "Hello"` |
| 整數 | `valueInteger` | `"valueInteger": 42` |
| 布林 | `valueBoolean` | `"valueBoolean": true` |
| 日期 | `valueDate` | `"valueDate": "2024-01-15"` |
| 代碼 | `valueCode` | `"valueCode": "male"` |
| 編碼概念 | `valueCodeableConcept` | `"valueCodeableConcept": { "coding": [...] }` |
| 參照 | `valueReference` | `"valueReference": { "reference": "Patient/123" }` |

---

## 在 Resource 裡面使用 Extension

Extension 放在 Resource 的 `extension` 陣列中：

```json
{
  "resourceType": "Patient",
  "id": "tw-patient-001",
  "extension": [
    {
      "url": "http://example.org/fhir/StructureDefinition/patient-nationality",
      "valueCodeableConcept": {
        "coding": [
          {
            "system": "urn:iso:std:iso:3166",
            "code": "TW",
            "display": "Taiwan"
          }
        ]
      }
    }
  ],
  "name": [{ "text": "王小明" }],
  "gender": "male"
}
```

在這個例子中：
- `extension` 陣列裡有一個 Extension
- `url` 指向這個 Extension 的定義
- `valueCodeableConcept` 存的是「國籍 = 台灣」

---

## 台灣 TW Core 的 Extension 範例

### 範例 1：病人的國籍

```json
{
  "url": "http://hl7.org/fhir/StructureDefinition/patient-nationality",
  "extension": [
    {
      "url": "code",
      "valueCodeableConcept": {
        "coding": [
          {
            "system": "urn:iso:std:iso:3166",
            "code": "TW",
            "display": "Taiwan"
          }
        ]
      }
    }
  ]
}
```

### 範例 2：台灣身分證字號（用 identifier，不需要 Extension）

其實台灣的身分證字號可以用標準的 `identifier` 欄位：

```json
{
  "resourceType": "Patient",
  "identifier": [
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "NNxxx",
            "display": "National Person Identifier"
          }
        ]
      },
      "system": "http://www.moi.gov.tw/twid",
      "value": "A123456789"
    }
  ],
  "name": [{ "text": "王小明" }]
}
```

這裡不需要 Extension，因為 FHIR 的 `identifier` 夠靈活。

**原則：能用標準欄位就用標準欄位，真的不夠才用 Extension。**

---

## 巢狀 Extension（Extension 裡面再包 Extension）

有些 Extension 比較複雜，裡面會再包子 Extension：

```json
{
  "url": "http://example.org/fhir/StructureDefinition/address-detail",
  "extension": [
    {
      "url": "city",
      "valueString": "台北市"
    },
    {
      "url": "district",
      "valueString": "信義區"
    },
    {
      "url": "section",
      "valueString": "松仁路"
    },
    {
      "url": "number",
      "valueString": "100號"
    }
  ]
}
```

外面的 Extension 沒有 `valueXxx`（因為它的值就是裡面那些子 Extension）。

---

## modifierExtension — 會改變語義的擴充

FHIR 有兩種 Extension：

| 類型 | 說明 | 影響 |
|------|------|------|
| `extension` | 普通擴充，提供額外資訊 | 不影響對這筆資料的理解 |
| `modifierExtension` | 修飾擴充，改變資料的意義 | 如果不認識它，你可能會誤解資料 |

### modifierExtension 的例子

```json
{
  "resourceType": "AllergyIntolerance",
  "modifierExtension": [
    {
      "url": "http://example.org/fhir/StructureDefinition/allergy-certainty",
      "valueCode": "refuted"
    }
  ],
  "code": {
    "text": "花生過敏"
  }
}
```

這筆資料記錄的是「花生過敏」，但 modifierExtension 說它的確定性是 `refuted`（已排除）。

如果你不看 modifierExtension，你會以為這個病人對花生過敏。但實際上是「已經排除花生過敏」。

**所以 modifierExtension 一定要看！不能忽略。**

---

## Extension 的使用原則

### 什麼時候該用 Extension？

1. 標準欄位真的找不到適合的地方放這個資料
2. 檢查過所有相關的標準欄位和常見的 Extension
3. 確認這個資料對你的情境是必要的

### 什麼時候不該用 Extension？

1. 標準欄位已經有對應的欄位 → 用標準欄位
2. 資料可以用 `identifier`、`coding` 等通用機制表達 → 用通用機制
3. 只是「可能以後會用到」→ YAGNI，不用先建

### Extension 的發現順序

1. 先看 FHIR 標準是否已經定義了你需要的 Extension
2. 再看 TW Core IG 是否有定義
3. 再看其他國家的 IG 是否有類似的定義
4. 最後才自己定義

---

## 本課重點整理

1. **Extension** 是 FHIR 的自訂欄位機制
2. 結構：`url`（定義在哪）+ `valueXxx`（值）
3. 放在 Resource 的 `extension` 陣列裡
4. **modifierExtension** 會改變資料的語義，不能忽略
5. 原則：**能用標準欄位就不要用 Extension**
6. 台灣的 TW Core IG 定義了很多台灣專用的 Extension

---

## 小測驗

1. 什麼情況下你應該使用 Extension 而不是標準欄位？
2. Extension 的 `url` 欄位有什麼作用？
3. `extension` 和 `modifierExtension` 的差別是什麼？
4. 如果你要在 Patient 上記錄「血型」，你會用 Extension 還是標準欄位？

---

> 下一課：第 15 課 — Profile 與 Implementation Guide：規範你的資料長什麼樣
