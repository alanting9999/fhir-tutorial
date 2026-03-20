---
title: "第 07 課：用 Postman 撈資料（GET）"
weight: 7
---

## 前置準備

確認你已經完成：
- [x] 安裝 Postman
- [x] 建立「FHIR 學習」Collection
- [x] 設定 base_url 環境變數（`https://hapi.fhir.org/baseR4`）

---

## GET 是什麼？

GET 就是「讀取」。你對伺服器說：「把資料給我看。」

在 FHIR 裡，GET 有兩種用法：
1. **讀取一筆特定的資料**（Read）
2. **搜尋多筆資料**（Search）

---

## 實作一：讀取特定一筆病人資料（Read）

### 步驟

1. Postman 動作選 **GET**
2. 網址輸入：
   ```
   {{base_url}}/Patient?_count=1&_format=json
   ```
3. 點 **Send**
4. 在回應結果中，找到某個病人的 `id`（例如 `"id": "592912"`）
5. 用那個 id 再發一次請求：
   ```
   {{base_url}}/Patient/592912
   ```

### 觀察回應

第一次（搜尋）回傳的是一個 **Bundle**（包含多筆）：
```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 12345,
  "entry": [
    { "resource": { "resourceType": "Patient", ... } }
  ]
}
```

第二次（讀取特定一筆）回傳的直接是 **Patient**：
```json
{
  "resourceType": "Patient",
  "id": "592912",
  "name": [...],
  ...
}
```

**差別：搜尋回傳 Bundle，讀取特定一筆直接回傳 Resource。**

---

## 實作二：搜尋病人（Search）

FHIR 提供很多搜尋參數。用 `?` 開頭，`&` 連接多個條件。

### 搜尋範例 1：依姓名搜尋

```
{{base_url}}/Patient?name=Smith&_count=5&_format=json
```

意思：找名字包含 "Smith" 的病人，最多給我 5 筆。

### 搜尋範例 2：依性別搜尋

```
{{base_url}}/Patient?gender=female&_count=5&_format=json
```

意思：找所有女性病人，最多 5 筆。

### 搜尋範例 3：組合搜尋

```
{{base_url}}/Patient?name=Smith&gender=male&_count=5&_format=json
```

意思：找名字包含 "Smith" 的男性病人。

### 搜尋範例 4：依出生日期搜尋

```
{{base_url}}/Patient?birthdate=1990-01-01&_count=5&_format=json
```

也可以用比較運算子：
```
{{base_url}}/Patient?birthdate=gt1990-01-01&_count=5&_format=json
```

| 前綴 | 意思 | 範例 |
|------|------|------|
| `eq` | 等於（預設） | `birthdate=eq1990-01-01` |
| `gt` | 大於（晚於） | `birthdate=gt1990-01-01` |
| `lt` | 小於（早於） | `birthdate=lt1990-01-01` |
| `ge` | 大於等於 | `birthdate=ge1990-01-01` |
| `le` | 小於等於 | `birthdate=le1990-01-01` |

---

## 實作三：搜尋 Observation（檢驗結果）

### 範例 1：查某個病人的所有檢驗

先找到一個有資料的病人 ID，然後：
```
{{base_url}}/Observation?patient=592912&_count=5&_format=json
```

### 範例 2：查特定檢驗項目

用 LOINC 代碼搜尋血糖：
```
{{base_url}}/Observation?code=15074-8&_count=3&_format=json
```

### 範例 3：查某個病人的特定檢驗

```
{{base_url}}/Observation?patient=592912&code=15074-8&_format=json
```

---

## 實作四：搜尋 MedicationRequest（處方）

```
{{base_url}}/MedicationRequest?patient=592912&_count=3&_format=json
```

---

## 常用的搜尋控制參數

這些參數以 `_` 開頭，是 FHIR 通用的控制參數：

| 參數 | 用途 | 範例 |
|------|------|------|
| `_count` | 限制回傳筆數 | `_count=10` |
| `_format` | 指定回傳格式 | `_format=json` |
| `_sort` | 排序 | `_sort=name`（正序）`_sort=-name`（倒序） |
| `_include` | 一併帶出關聯的資源 | `_include=Observation:patient` |
| `_summary` | 只回傳摘要 | `_summary=true` |
| `_elements` | 只回傳特定欄位 | `_elements=name,gender` |

### 範例：只回傳病人的姓名和性別

```
{{base_url}}/Patient?_count=5&_elements=name,gender&_format=json
```

### 範例：按姓名排序

```
{{base_url}}/Patient?_count=10&_sort=name&_format=json
```

---

## 如何解讀回應中的 Bundle

搜尋結果都包在 Bundle 裡，結構如下：

```json
{
  "resourceType": "Bundle",
  "type": "searchset",
  "total": 1234,           ← 符合條件的總筆數
  "link": [
    {
      "relation": "self",
      "url": "目前這頁的網址"
    },
    {
      "relation": "next",
      "url": "下一頁的網址"   ← 如果資料很多，會有分頁
    }
  ],
  "entry": [               ← 實際的資料在這裡
    {
      "fullUrl": "這筆資料的完整網址",
      "resource": {
        "resourceType": "Patient",
        "id": "123",
        ...                ← 實際的 Resource 內容
      }
    },
    {
      "fullUrl": "...",
      "resource": { ... }  ← 第二筆
    }
  ]
}
```

### 重點

- `total`：告訴你總共有多少筆符合條件
- `link` 裡的 `next`：如果有下一頁，把那個 URL 貼到 Postman 就能看下一頁
- `entry`：實際的資料陣列，每個 entry 裡面有一個 `resource`

---

## 練習清單

請在 Postman 中實際操作以下練習，並把每個請求存到你的「FHIR 學習」Collection：

| # | 請求名稱 | 網址 |
|---|---------|------|
| 1 | 取得病人列表 | `{{base_url}}/Patient?_count=5&_format=json` |
| 2 | 搜尋特定姓名 | `{{base_url}}/Patient?name=Smith&_count=5&_format=json` |
| 3 | 讀取特定病人 | `{{base_url}}/Patient/{找到的ID}` |
| 4 | 查病人的檢驗 | `{{base_url}}/Observation?patient={ID}&_count=5&_format=json` |
| 5 | 查特定檢驗項目 | `{{base_url}}/Observation?code=15074-8&_count=3&_format=json` |
| 6 | 查病人的處方 | `{{base_url}}/MedicationRequest?patient={ID}&_count=3&_format=json` |

---

## 本課重點整理

1. **GET** 有兩種用法：讀取特定一筆（Read）和搜尋多筆（Search）
2. 搜尋用 `?` 加參數，多個條件用 `&` 連接
3. 搜尋結果回傳 **Bundle**，實際資料在 `entry` 裡
4. 日期搜尋可以用 `gt`、`lt`、`ge`、`le` 等前綴
5. `_count`、`_sort`、`_elements` 等控制參數很實用

---

> 下一課：第 08 課 — 用 Postman 上傳一筆病人資料（POST）
