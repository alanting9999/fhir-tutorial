---
title: "第 13 課：CodeSystem 與 ValueSet"
weight: 13
---

## 為什麼需要代碼系統？

想像一個情境：

- A 醫院在病歷上寫「感冒」
- B 醫院在病歷上寫「上呼吸道感染」
- C 醫院在病歷上寫「Common Cold」

三間醫院講的是**同一件事**，但文字都不一樣。電腦要怎麼知道這三筆是相同的診斷？

**解決方案：大家都用同一套代碼。**

> 「感冒」= ICD-10 代碼 **J06.9**

不管你用中文、英文、日文寫，只要代碼是 J06.9，電腦就知道你在講同一個診斷。

---

## 什麼是 CodeSystem？

**CodeSystem（代碼系統）= 一本代碼字典**

就像：
- 英漢字典收錄了所有英文單字和對應的中文翻譯
- CodeSystem 收錄了所有代碼和對應的描述

### 常見的 CodeSystem

| CodeSystem | 用途 | 範例 |
|-----------|------|------|
| **ICD-10-CM** | 疾病診斷 | J06.9 = 急性上呼吸道感染 |
| **LOINC** | 檢驗項目 | 15074-8 = 血糖 |
| **SNOMED CT** | 臨床術語（最全面） | 386661006 = 發燒 |
| **RxNorm** | 藥品 | 161 = Acetaminophen |
| **ATC** | 藥品分類 | N02BE01 = Paracetamol |
| **CPT** | 醫療處置 | 99213 = 門診追蹤 |
| **NHI (台灣)** | 健保代碼 | 台灣特有的藥品、診療代碼 |

### 在 FHIR 中，每個 CodeSystem 都有一個網址（URI）

| CodeSystem | URI |
|-----------|-----|
| ICD-10-CM | `http://hl7.org/fhir/sid/icd-10-cm` |
| LOINC | `http://loinc.org` |
| SNOMED CT | `http://snomed.info/sct` |
| RxNorm | `http://www.nlm.nih.gov/research/umls/rxnorm` |

---

## 在 FHIR 中使用代碼：coding 結構

你在之前的課程已經看過很多次了：

```json
{
  "coding": [
    {
      "system": "http://loinc.org",
      "code": "15074-8",
      "display": "Glucose [Moles/volume] in Blood"
    }
  ],
  "text": "血糖"
}
```

| 欄位 | 說明 | 比喻 |
|------|------|------|
| `system` | 代碼來自哪本字典 | 「這是英漢字典」 |
| `code` | 代碼本身 | 「查第 123 頁」 |
| `display` | 人看得懂的描述 | 「這個字的意思是...」 |
| `text` | 自由文字描述 | 「用白話文再說一次」 |

### 為什麼 coding 是陣列？

因為同一個東西可能在**多個代碼系統**中都有代碼：

```json
{
  "coding": [
    {
      "system": "http://hl7.org/fhir/sid/icd-10-cm",
      "code": "J06.9",
      "display": "Acute upper respiratory infection, unspecified"
    },
    {
      "system": "http://snomed.info/sct",
      "code": "54150009",
      "display": "Upper respiratory infection"
    }
  ],
  "text": "急性上呼吸道感染"
}
```

同一個診斷：
- 在 ICD-10 裡是 **J06.9**
- 在 SNOMED CT 裡是 **54150009**

兩個代碼放在同一個 coding 陣列裡，都表示同一件事。

---

## 什麼是 ValueSet？

**ValueSet（值集）= 從字典中挑出來的「允許清單」**

CodeSystem 是一整本字典（可能有幾萬個代碼），而 ValueSet 是「從字典中選出某些特定的代碼」。

### 比喻

| | CodeSystem | ValueSet |
|---|-----------|----------|
| 比喻 | 整本英文字典（幾萬個字） | 英文考試的單字範圍（只有 500 個字） |
| 內容 | 所有代碼 | 允許使用的代碼子集合 |
| 用途 | 定義代碼 | 限制可選範圍 |

### 範例

FHIR 規定 Patient 的 `gender` 欄位只能填以下四個值：

```
ValueSet: AdministrativeGender
├── male    （男性）
├── female  （女性）
├── other   （其他）
└── unknown （未知）
```

你不能填 `"gender": "超人"`，因為它不在 ValueSet 裡。

### 更實際的範例

台灣的 TW Core 可能規定「Observation 的 category 只能用以下值」：

```
ValueSet: TW Observation Category
├── laboratory     （檢驗）
├── vital-signs    （生命徵象）
├── imaging        （影像）
├── procedure      （處置）
├── social-history （社會史）
└── exam           （理學檢查）
```

---

## CodeSystem 和 ValueSet 的關係

```
CodeSystem A（代碼系統 A）      CodeSystem B（代碼系統 B）
有 10000 個代碼                有 50000 個代碼
    |                              |
    |  挑選                        |  挑選
    ↓                              ↓
+-------------------------------------------+
|          ValueSet（值集）                  |
|  從 A 挑了 5 個 + 從 B 挑了 3 個            |
|  = 一共 8 個允許的代碼                      |
+-------------------------------------------+
```

一個 ValueSet 可以包含來自**多個不同 CodeSystem** 的代碼。

---

## 台灣常用的代碼系統

| 代碼系統 | 用途 | 範例 |
|---------|------|------|
| ICD-10-CM | 疾病診斷碼 | E11.9 = 第二型糖尿病 |
| ICD-10-PCS | 住院處置碼 | 0HB... = 皮膚切除 |
| LOINC | 檢驗項目 | 15074-8 = 血糖 |
| 健保藥品代碼 | 台灣健保藥品 | AC12345100 |
| 健保診療代碼 | 台灣健保診療項目 | 各種檢查、處置的代碼 |
| 醫事機構代碼 | 醫院識別 | 各醫院的唯一代碼 |

---

## 實作：看懂一個包含多種代碼的 Resource

```json
{
  "resourceType": "Condition",
  "clinicalStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-clinical",
        "code": "active",
        "display": "Active"
      }
    ]
  },
  "verificationStatus": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/condition-ver-status",
        "code": "confirmed",
        "display": "Confirmed"
      }
    ]
  },
  "category": [
    {
      "coding": [
        {
          "system": "http://terminology.hl7.org/CodeSystem/condition-category",
          "code": "encounter-diagnosis",
          "display": "Encounter Diagnosis"
        }
      ]
    }
  ],
  "code": {
    "coding": [
      {
        "system": "http://hl7.org/fhir/sid/icd-10-cm",
        "code": "E11.9",
        "display": "Type 2 diabetes mellitus without complications"
      }
    ],
    "text": "第二型糖尿病"
  },
  "subject": {
    "reference": "Patient/123"
  }
}
```

### 逐欄位解讀

| 欄位 | 代碼系統 | 代碼 | 意思 |
|------|---------|------|------|
| `clinicalStatus` | condition-clinical | `active` | 此疾病目前「活躍中」 |
| `verificationStatus` | condition-ver-status | `confirmed` | 已「確認」的診斷 |
| `category` | condition-category | `encounter-diagnosis` | 這是「就醫診斷」 |
| `code` | ICD-10-CM | `E11.9` | 第二型糖尿病 |

---

## 如何查詢代碼？

### 1. LOINC 代碼查詢

LOINC 官方搜尋工具可以幫你找到檢驗項目的代碼。

### 2. ICD-10 代碼查詢

可以搜尋「ICD-10 查詢」找到線上工具，輸入疾病名稱就能查到代碼。

### 3. SNOMED CT 代碼查詢

SNOMED CT 瀏覽器可以搜尋臨床術語的代碼。

### 4. 台灣健保代碼

衛福部健保署網站提供各種健保代碼查詢。

---

## 本課重點整理

1. **CodeSystem** 是「代碼字典」，定義所有可用的代碼
2. **ValueSet** 是「允許清單」，從字典中挑出特定代碼
3. FHIR 用 `coding` 結構（system + code + display）來使用代碼
4. 一個欄位可以同時包含多個代碼系統的代碼
5. 台灣常用的代碼系統：ICD-10、LOINC、健保代碼
6. 記住：`system` 告訴你「哪本字典」，`code` 是「第幾頁」

---

## 小測驗

1. 如果你要記錄一個「糖尿病」的診斷，應該用哪個 CodeSystem？代碼是什麼？
2. coding 裡的 `system` 欄位的作用是什麼？
3. CodeSystem 和 ValueSet 最大的差別是什麼？
4. 為什麼 coding 是陣列（可以放多個）？

---

> 下一課：第 14 課 — Extension：自定義擴充欄位
