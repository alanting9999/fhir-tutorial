---
title: "第 10 課：搜尋功能進階"
weight: 10
---

## 為什麼搜尋這麼重要？

在真實的醫療系統中，一間醫院可能有**數十萬筆**病人資料。你不可能每次都把所有資料抓回來一筆一筆看。

搜尋功能讓你精確地找到你需要的那幾筆資料。

---

## 搜尋的基本語法

```
GET {{base_url}}/Resource類型?參數1=值1&參數2=值2
```

- `?` 開始搜尋條件
- `&` 連接多個條件
- 多個條件之間是 **AND**（全部都要符合）

---

## 一、各 Resource 常用的搜尋參數

### Patient 搜尋參數

| 參數 | 說明 | 範例 |
|------|------|------|
| `name` | 姓名（模糊搜尋） | `?name=王` |
| `family` | 姓氏 | `?family=王` |
| `given` | 名字 | `?given=小明` |
| `gender` | 性別 | `?gender=male` |
| `birthdate` | 出生日期 | `?birthdate=1990-05-15` |
| `identifier` | 身分識別碼 | `?identifier=A123456789` |
| `phone` | 電話 | `?phone=0912345678` |
| `email` | 電子郵件 | `?email=test@example.com` |
| `address` | 地址 | `?address=台北` |
| `address-city` | 城市 | `?address-city=台北市` |

### Observation 搜尋參數

| 參數 | 說明 | 範例 |
|------|------|------|
| `patient` | 病人 ID | `?patient=123` |
| `code` | 檢驗項目代碼（LOINC） | `?code=15074-8` |
| `category` | 分類 | `?category=laboratory` |
| `status` | 狀態 | `?status=final` |
| `date` | 檢查日期 | `?date=2024-01-15` |
| `value-quantity` | 數值 | `?value-quantity=gt100` |

### MedicationRequest 搜尋參數

| 參數 | 說明 | 範例 |
|------|------|------|
| `patient` | 病人 ID | `?patient=123` |
| `status` | 狀態 | `?status=active` |
| `intent` | 意圖 | `?intent=order` |
| `authoredon` | 開立日期 | `?authoredon=2024-01-15` |
| `medication` | 藥品 | `?medication=...` |

### Encounter 搜尋參數

| 參數 | 說明 | 範例 |
|------|------|------|
| `patient` | 病人 ID | `?patient=123` |
| `status` | 狀態 | `?status=finished` |
| `date` | 就醫日期 | `?date=2024-01-15` |
| `class` | 類別（門診/住院/急診） | `?class=AMB` |

---

## 二、日期搜尋的進階用法

### 前綴運算子

| 前綴 | 意思 | 範例 |
|------|------|------|
| `eq` | 等於（預設） | `date=eq2024-01-15` |
| `ne` | 不等於 | `date=ne2024-01-15` |
| `gt` | 晚於 | `date=gt2024-01-01` |
| `lt` | 早於 | `date=lt2024-12-31` |
| `ge` | 晚於或等於 | `date=ge2024-01-01` |
| `le` | 早於或等於 | `date=le2024-12-31` |

### 日期範圍搜尋

找 2024 年 1 月份的所有檢驗：
```
{{base_url}}/Observation?date=ge2024-01-01&date=le2024-01-31&_count=10&_format=json
```

注意：同一個參數可以出現兩次！第一個 `date` 是「開始日期」，第二個是「結束日期」。

---

## 三、Token 搜尋（代碼搜尋）

當搜尋的欄位是一個 coding（有 system 和 code），你可以這樣搜：

### 格式
```
?參數=system|code
```

### 範例

搜尋 LOINC 代碼為 15074-8 的 Observation：
```
{{base_url}}/Observation?code=http://loinc.org|15074-8&_count=5&_format=json
```

`http://loinc.org|15074-8` 的意思是：
- system = `http://loinc.org`
- code = `15074-8`
- 用 `|`（管線符號）分隔

如果不指定 system，只搜 code：
```
?code=15074-8
```

---

## 四、字串搜尋的修飾詞

### 精確搜尋 vs 模糊搜尋

| 語法 | 搜尋方式 | 範例 |
|------|---------|------|
| `name=王` | 模糊搜尋（預設） | 會找到「王小明」「王大華」 |
| `name:exact=王小明` | 精確搜尋 | 只會找到「王小明」 |
| `name:contains=小` | 包含搜尋 | 會找到任何名字包含「小」的 |

### 修飾詞語法
```
?參數:修飾詞=值
```

---

## 五、_include 和 _revinclude — 關聯資料一起帶出

### 問題情境

你搜尋了一筆 Observation，看到 `subject` 指向 `Patient/123`，但你還要再發一次 GET 才能看到病人的詳細資料。能不能一次就把病人資料也帶出來？

### _include：一併帶出「我指向的資源」

```
{{base_url}}/Observation?code=15074-8&_include=Observation:patient&_count=3&_format=json
```

意思：搜尋 Observation，同時把 Observation 指向的 Patient 一起帶出來。

回傳的 Bundle 裡面會同時有 Observation 和對應的 Patient。

### _revinclude：一併帶出「指向我的資源」

```
{{base_url}}/Patient?name=Smith&_revinclude=Observation:patient&_count=3&_format=json
```

意思：搜尋 Patient，同時把所有「指向這些 Patient」的 Observation 帶出來。

### 圖解

```
_include（帶出我指向的）：
Observation --指向--> Patient
   搜這個              也帶出這個

_revinclude（帶出指向我的）：
Patient <--被指向-- Observation
搜這個               也帶出這些
```

---

## 六、搜尋結果的控制參數

| 參數 | 用途 | 範例 |
|------|------|------|
| `_count` | 每頁筆數 | `_count=20` |
| `_sort` | 排序（加 `-` 倒序） | `_sort=-date`（最新的在前） |
| `_elements` | 只回傳特定欄位 | `_elements=name,gender` |
| `_summary` | 只回傳摘要 | `_summary=true` |
| `_total` | 是否計算總筆數 | `_total=accurate` |
| `_format` | 回傳格式 | `_format=json` |

### 排序範例

按出生日期排序，最年輕的在前：
```
{{base_url}}/Patient?_sort=-birthdate&_count=10&_format=json
```

按檢驗日期排序，最新的在前：
```
{{base_url}}/Observation?patient=123&_sort=-date&_count=10&_format=json
```

---

## 七、分頁

當搜尋結果很多時，FHIR 會自動分頁。

### 如何翻頁

在回傳的 Bundle 裡面找 `link`：

```json
{
  "resourceType": "Bundle",
  "link": [
    {
      "relation": "self",
      "url": "https://hapi.fhir.org/baseR4/Patient?_count=10"
    },
    {
      "relation": "next",
      "url": "https://hapi.fhir.org/baseR4?_getpages=xxx&_pageId=yyy"
    },
    {
      "relation": "previous",
      "url": "..."
    }
  ]
}
```

- `self`：目前這頁
- `next`：下一頁 → 把這個 URL 直接貼到 Postman 就能看下一頁
- `previous`：上一頁

---

## 綜合練習：完整的搜尋情境

### 情境：找出某位病人最近一個月的所有異常檢驗結果

```
步驟 1：找到病人
GET {{base_url}}/Patient?name=Smith&_count=1&_format=json
→ 記下 Patient ID

步驟 2：查該病人最近一個月的檢驗
GET {{base_url}}/Observation?patient={ID}&date=ge2024-01-01&date=le2024-01-31&_sort=-date&_format=json

步驟 3：如果要一次帶出病人資料
GET {{base_url}}/Observation?patient={ID}&date=ge2024-01-01&_include=Observation:patient&_format=json
```

---

## 本課重點整理

1. 每種 Resource 有自己的搜尋參數
2. 日期搜尋可以用前綴（gt、lt、ge、le）做範圍搜尋
3. Token 搜尋用 `system|code` 格式
4. 字串搜尋有 `:exact` 和 `:contains` 修飾詞
5. `_include` / `_revinclude` 可以一次帶出關聯資料
6. `_sort`、`_count`、`_elements` 控制回傳結果
7. 搜尋結果自動分頁，用 `link.next` 翻頁

---

## 練習清單

在 Postman 中試試以下搜尋：

1. 搜尋所有男性病人，按姓名排序，只看前 5 筆
2. 搜尋特定病人的所有 Observation，按日期倒序排列
3. 搜尋特定 LOINC 代碼的 Observation，同時帶出病人資料（_include）
4. 搜尋某個日期範圍內的 Observation
5. 只回傳 Patient 的 name 和 birthDate 欄位

---

## 恭喜！第二階段完成！

到這裡，你已經學會了：
- 用 GET 搜尋和讀取資料
- 用 POST 新增資料
- 用 PUT 更新資料
- 用 DELETE 刪除資料
- 用各種搜尋參數精確找到你要的資料

你已經具備了操作 FHIR API 的基本能力！

---

> 下一課：第 11 課 — Bundle：打包多筆資料（進入第三階段）
