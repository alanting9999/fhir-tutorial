---
title: "第 15 課：Profile 與 Implementation Guide"
weight: 15
---

## 從一個問題開始

FHIR 的 Patient Resource 有很多欄位，但大部分都是「選填」的。

問題來了：
- A 醫院的 Patient 只填了姓名和性別
- B 醫院的 Patient 填了姓名、生日、身分證字號、地址、電話
- C 醫院的 Patient 填了其他完全不同的欄位

雖然都是合法的 FHIR Patient，但**欄位差異太大**，交換資料時還是會出問題。

**我們需要一個「規範」來統一大家到底要填哪些欄位。**

---

## 什麼是 Profile？

**Profile（剖面/規範）= 對 Resource 的「客製化規格書」**

Profile 規定：
- 哪些欄位是**必填**的
- 哪些欄位是**選填**的
- 欄位的值只能是**哪些選項**
- 需要加哪些 **Extension**
- 資料類型和格式的**限制**

### 生活比喻

| FHIR 標準 | Profile |
|-----------|---------|
| 一張空白的「入學申請表」模板 | 「台大的入學申請表」—— 規定哪些欄位必填、格式怎麼寫 |
| 可以不填的欄位很多 | 某些欄位被標為必填，不填就不收件 |

---

## Profile 規定了什麼？

### 1. Cardinality（基數）— 欄位要填幾個？

| 標記 | 意思 | 範例 |
|------|------|------|
| `0..0` | 不能有（禁止使用） | 禁止填某個欄位 |
| `0..1` | 選填，最多一個 | 出生日期（有就填，沒有也可以） |
| `0..*` | 選填，可以多個 | 電話號碼（可以填 0 到多個） |
| `1..1` | **必填，恰好一個** | 姓名（一定要填，只能一個） |
| `1..*` | **必填，至少一個** | 識別碼（至少要一個） |

### 2. Must Support（必須支援）

標記為 `Must Support` 的欄位表示：
- 如果你有這個資料，你**必須填入**
- 收到資料的系統**必須能處理**這個欄位

### 3. Binding（綁定）— 限制可用的代碼

規定某個欄位只能用特定 ValueSet 中的代碼：

```
欄位: gender
綁定: AdministrativeGender (required)
只能填: male / female / other / unknown
```

綁定強度：

| 強度 | 說明 |
|------|------|
| `required` | **必須**用指定 ValueSet 中的代碼 |
| `extensible` | 盡量用，如果不夠可以自己加 |
| `preferred` | 建議用，但不強制 |
| `example` | 只是範例參考 |

### 4. 固定值（Fixed Value）

某些欄位的值是固定的：

```
resourceType = "Patient"（固定）
meta.profile = "http://某個Profile的URL"（固定）
```

---

## Profile 長什麼樣？

Profile 本身也是一個 FHIR Resource，叫做 **StructureDefinition**。

但你通常不會直接看 StructureDefinition 的 JSON（太複雜了），而是看它的**網頁版文件**。

### Profile 網頁通常包含

1. **差異表（Differential）**：跟原始 Resource 比，改了什麼
2. **完整表（Snapshot）**：完整的欄位規格
3. **範例（Examples）**：符合這個 Profile 的範例資料
4. **使用說明**：怎麼使用這個 Profile

---

## 什麼是 Implementation Guide（IG）？

**Implementation Guide（實作指引）= 一整套的規範文件**

如果 Profile 是「一張表格的規格書」，那 IG 就是「整本使用手冊」。

### IG 包含什麼？

| 內容 | 說明 |
|------|------|
| 多個 Profile | 規範各種 Resource 該怎麼填 |
| 多個 Extension | 定義需要的擴充欄位 |
| 多個 ValueSet | 定義可用的代碼集合 |
| 多個 CodeSystem | 定義自己的代碼系統 |
| 範例資料 | 展示正確的資料格式 |
| 文字說明 | 使用情境、流程說明 |
| CapabilityStatement | 伺服器需要支援哪些功能 |

### 比喻

| | Profile | Implementation Guide |
|---|---------|---------------------|
| 比喻 | 一張表格的填寫規則 | 整本作業指導書 |
| 範圍 | 一個 Resource | 整個系統/專案 |
| 包含 | 一個 Resource 的欄位規範 | 多個 Profile + Extension + ValueSet + 說明文件 |

---

## 台灣的 TW Core IG

台灣有自己的 Implementation Guide，叫做 **TW Core IG**。

### TW Core IG 規範了什麼？

- **TW Core Patient**：台灣的病人資料該怎麼填
  - 身分證字號要放在 identifier，用特定的 system
  - 姓名必填
  - 性別必填

- **TW Core Observation**：台灣的檢驗結果該怎麼填
  - 必須使用 LOINC 代碼
  - status 必填
  - subject 必填

- **TW Core Condition**：台灣的診斷該怎麼填
  - 必須使用 ICD-10-CM 代碼

- **TW Core MedicationRequest**：台灣的處方該怎麼填
  - 要包含健保藥品代碼

### 在資料中宣告使用的 Profile

在 Resource 的 `meta.profile` 中宣告：

```json
{
  "resourceType": "Patient",
  "meta": {
    "profile": [
      "https://twcore.mohw.gov.tw/ig/twcore/StructureDefinition/Patient-twcore"
    ]
  },
  "identifier": [
    {
      "use": "official",
      "system": "http://www.moi.gov.tw/twid",
      "value": "A123456789"
    }
  ],
  "name": [
    {
      "use": "official",
      "text": "王小明"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15"
}
```

`meta.profile` 告訴系統：「這筆資料遵循 TW Core Patient Profile。」

---

## 資料驗證（Validation）

有了 Profile，就可以**驗證**一筆資料是否合規。

### 驗證什麼？

- 必填欄位有沒有填？
- 代碼是不是在允許的 ValueSet 裡？
- 資料格式對不對？
- Extension 用得對不對？

### 怎麼驗證？

1. **FHIR Validator**：官方提供的驗證工具
2. **HAPI FHIR Server**：內建驗證功能
3. **Postman 手動測試**：POST 資料到有開啟驗證的伺服器

### 在 Postman 中驗證

你可以用 FHIR 的 `$validate` 操作：

```
POST {{base_url}}/Patient/$validate
Content-Type: application/fhir+json

{
  "resourceType": "Patient",
  "meta": {
    "profile": ["某個Profile的URL"]
  },
  ...你的資料...
}
```

伺服器會回傳 **OperationOutcome**，告訴你資料是否合規：

```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "error",
      "code": "required",
      "diagnostics": "Patient.identifier: minimum required = 1, but only found 0"
    }
  ]
}
```

意思：identifier 至少要一個，但你一個都沒填。

如果全部通過：
```json
{
  "resourceType": "OperationOutcome",
  "issue": [
    {
      "severity": "information",
      "code": "informational",
      "diagnostics": "All OK"
    }
  ]
}
```

---

## Profile 的層級關係

```
FHIR 標準 Resource（最寬鬆）
    ↓ 加上限制
國際通用 Profile
    ↓ 加上更多限制
TW Core Profile（台灣的規範）
    ↓ 加上更更多限制
醫院自己的 Profile（最嚴格）
```

每一層都是在上一層的基礎上**加上更多限制**。

就像：
- 國際法 → 適用全球
- 台灣法律 → 在國際法基礎上加上台灣的規定
- 醫院規章 → 在台灣法律基礎上加上醫院自己的規定

---

## 本課重點整理

1. **Profile** 規範 Resource 的欄位規則（必填、選填、允許的代碼）
2. **Implementation Guide (IG)** 是一整套規範（包含多個 Profile、Extension、ValueSet）
3. 台灣的 **TW Core IG** 定義了台灣醫療資料的標準格式
4. 用 `meta.profile` 宣告資料遵循哪個 Profile
5. 可以用 `$validate` 操作來驗證資料是否合規
6. Profile 是分層的，越下層越嚴格

---

## 小測驗

1. Profile 和 Implementation Guide 的關係是什麼？
2. Cardinality `1..*` 代表什麼意思？
3. Binding 強度為 `required` 代表什麼？
4. 如何在一筆資料中宣告它遵循某個 Profile？
5. TW Core IG 是誰制定的？

---

## 恭喜！第三階段完成！

到這裡，你已經掌握了 FHIR 的進階概念：
- Bundle 打包多筆資料
- Reference 建立資源關聯
- CodeSystem / ValueSet 標準代碼
- Extension 自定義擴充
- Profile / IG 資料規範

你已經超越了很多初學者的程度！

---

> 下一課：第 16 課 — TW Core IG 是什麼？（進入第四階段：台灣在地化）
