---
title: "第 16 課：TW Core IG 是什麼？"
weight: 16
---

## 回顧：為什麼需要在地化？

FHIR 是一個**國際標準**，設計成全世界通用。但每個國家的醫療制度不同：

| 項目 | 美國 | 台灣 | 日本 |
|------|------|------|------|
| 身分識別 | SSN（社會安全碼） | 身分證字號 | My Number |
| 保險制度 | 商業保險為主 | 全民健保 | 國民健康保險 |
| 診斷碼 | ICD-10-CM | ICD-10-CM + 健保碼 | ICD-10（日本版） |
| 藥品碼 | NDC / RxNorm | 健保藥品代碼 | YJ Code |

FHIR 標準沒辦法把每個國家的特殊需求都內建進去，所以每個國家需要自己的 **Implementation Guide（IG）**。

**TW Core IG 就是台灣版的 FHIR 實作指引。**

---

## TW Core IG 的基本資訊

| 項目 | 內容 |
|------|------|
| 全名 | 臺灣核心實作指引（TW Core Implementation Guide） |
| 制定者 | 衛生福利部 + HL7 Taiwan（台灣 HL7 協會） |
| FHIR 版本 | R4（4.0.1） |
| 狀態 | 持續更新中 |
| 用途 | 規範台灣醫療資訊系統的 FHIR 資料格式 |

---

## TW Core IG 包含什麼？

### 1. Profile（資料規範）

TW Core 定義了台灣專用的 Resource Profile：

| TW Core Profile | 基於 | 說明 |
|----------------|------|------|
| TW Core Patient | Patient | 台灣病人資料格式 |
| TW Core Practitioner | Practitioner | 台灣醫事人員資料格式 |
| TW Core Organization | Organization | 台灣醫療機構資料格式 |
| TW Core Encounter | Encounter | 台灣就醫紀錄格式 |
| TW Core Condition | Condition | 台灣診斷紀錄格式 |
| TW Core Observation | Observation | 台灣檢驗結果格式 |
| TW Core MedicationRequest | MedicationRequest | 台灣處方格式 |
| TW Core DiagnosticReport | DiagnosticReport | 台灣診斷報告格式 |
| TW Core Composition | Composition | 台灣臨床文件格式 |
| TW Core AllergyIntolerance | AllergyIntolerance | 台灣過敏紀錄格式 |
| TW Core Procedure | Procedure | 台灣處置紀錄格式 |
| TW Core ImagingStudy | ImagingStudy | 台灣影像檢查格式 |
| TW Core Media | Media | 台灣多媒體紀錄格式 |
| TW Core Location | Location | 台灣地點資料格式 |
| TW Core Medication | Medication | 台灣藥品資料格式 |
| TW Core Specimen | Specimen | 台灣檢體資料格式 |

### 2. Extension（擴充欄位）

針對台灣特有需求定義的額外欄位。

### 3. ValueSet 和 CodeSystem（代碼系統）

台灣專用的代碼集合，例如：

| 名稱 | 內容 |
|------|------|
| 臺灣醫事機構代碼 | 各醫院的識別碼 |
| 臺灣醫事人員類別 | 醫師、護理師、藥師等分類 |
| 臺灣行政區劃代碼 | 縣市、鄉鎮的代碼 |
| 健保藥品代碼 | NHI 藥品代碼 |
| 臺灣健保診療項目代碼 | 健保支付的診療項目 |

### 4. 範例資料

每個 Profile 都附有範例 JSON，告訴你正確的資料長什麼樣。

---

## TW Core 跟國際 FHIR 的關係

```
FHIR R4 國際標準（最基礎、最寬鬆）
    |
    ↓ 加上台灣的限制和擴充
TW Core IG（台灣核心規範）
    |
    ↓ 各醫院可以再加自己的規範
各醫院/專案的 IG（最嚴格）
```

### 舉例：Patient

| 層級 | name 欄位 | identifier 欄位 |
|------|----------|----------------|
| FHIR 標準 | 0..* (選填) | 0..* (選填) |
| TW Core | 1..* (必填至少一個) | 1..* (必填至少一個) |
| 某醫院 | 1..* + 必須含中文名 | 1..* + 必須含身分證字號 |

每一層都在上一層的基礎上加上更多限制。

---

## TW Core IG 的重要性

### 1. 政策推動

衛福部已經將 FHIR/TW Core 納入醫療資訊標準政策：
- 電子病歷交換逐步採用 FHIR
- 新的醫療資訊系統建議支援 FHIR
- 醫院評鑑可能會考核 FHIR 互通能力

### 2. 互通性測試（Connectathon）

HL7 Taiwan 定期舉辦 **FHIR Connectathon（聯測活動）**：
- 各醫院和廠商帶著自己的系統
- 互相測試資料交換是否成功
- 以 TW Core IG 作為共同標準

### 3. 產業需求

越來越多醫療資訊相關的工作要求了解 FHIR 和 TW Core：
- 醫院資訊室
- 醫療軟體公司
- 健康科技新創
- 政府衛生機關

---

## 如何閱讀 TW Core IG 文件

TW Core IG 的網頁文件結構通常如下：

```
首頁
├── 介紹（Introduction）
│   ├── 背景說明
│   ├── 適用範圍
│   └── 使用方式
├── Profile 列表
│   ├── TW Core Patient
│   │   ├── 結構定義（欄位表）
│   │   ├── 差異說明（跟標準比改了什麼）
│   │   └── 範例
│   ├── TW Core Observation
│   │   └── ...
│   └── ...
├── Extension 列表
├── ValueSet 列表
├── CodeSystem 列表
└── 範例（Examples）
```

### 閱讀 Profile 頁面的技巧

每個 Profile 頁面通常有一個**欄位表格**：

| 欄位路徑 | 基數 | 類型 | 說明 | Must Support |
|---------|------|------|------|-------------|
| Patient.identifier | 1..* | Identifier | 身分識別碼 | Y |
| Patient.name | 1..* | HumanName | 姓名 | Y |
| Patient.gender | 1..1 | code | 性別 | Y |
| Patient.birthDate | 0..1 | date | 出生日期 | Y |

**看基數就知道哪些必填：**
- `1..*` 或 `1..1` → 必填
- `0..*` 或 `0..1` → 選填
- Must Support = Y → 有資料就必須填

---

## 實作：建立一筆符合 TW Core 的 Patient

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
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "NNxxx"
          }
        ]
      },
      "system": "http://www.moi.gov.tw/twid",
      "value": "A123456789"
    },
    {
      "use": "official",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "MR"
          }
        ]
      },
      "system": "https://www.hospital-example.com.tw",
      "value": "MRN-20240001"
    }
  ],
  "active": true,
  "name": [
    {
      "use": "official",
      "text": "王小明"
    },
    {
      "use": "usual",
      "text": "小明"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "telecom": [
    {
      "system": "phone",
      "value": "0912-345-678",
      "use": "mobile"
    }
  ],
  "address": [
    {
      "use": "home",
      "text": "台北市信義區松仁路100號",
      "line": ["松仁路100號"],
      "city": "台北市",
      "district": "信義區",
      "postalCode": "110"
    }
  ]
}
```

### 這筆資料的重點

| 欄位 | 內容 | TW Core 要求 |
|------|------|-------------|
| `meta.profile` | 宣告使用 TW Core Patient | 建議填寫 |
| `identifier[0]` | 身分證字號 A123456789 | 必填至少一個 |
| `identifier[1]` | 病歷號 MRN-20240001 | 可以有多個 |
| `name` | 王小明 | 必填至少一個 |
| `gender` | male | 必填 |
| `birthDate` | 1990-05-15 | 建議填寫 |

---

## 本課重點整理

1. **TW Core IG** 是台灣的 FHIR 實作指引，由衛福部和 HL7 Taiwan 制定
2. 包含 Profile、Extension、ValueSet、CodeSystem 和範例
3. TW Core 是在國際 FHIR 標準之上，加上台灣特有的限制和擴充
4. 閱讀 Profile 時，看**基數**判斷必填/選填，看 **Must Support** 判斷重要性
5. 用 `meta.profile` 宣告資料遵循 TW Core Profile
6. TW Core 是台灣醫療資訊互通的基礎標準

---

## 小測驗

1. TW Core IG 是誰制定的？
2. TW Core 跟國際 FHIR 標準是什麼關係？
3. 在 TW Core Patient Profile 中，identifier 是必填還是選填？
4. Connectathon 是什麼活動？

---

> 下一課：第 17 課 — 台灣的 Patient Profile：身分證字號怎麼放？
