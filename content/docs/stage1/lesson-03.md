---
title: "第 03 課：常用 Resource 詳解"
weight: 3
---

## 為什麼先學這三個？

因為這三個 Resource 幾乎涵蓋了最基本的醫療情境：

- **Patient** → 病人是誰？
- **Observation** → 病人的檢查結果是什麼？
- **MedicationRequest** → 醫生開了什麼藥？

學會這三個，你就理解了 FHIR 80% 的運作邏輯。

---

## 一、Patient（病人）

### 用途
記錄一個病人的基本資料。就像你去醫院掛號時填的那張表。

### 主要欄位

| 欄位 | 說明 | 範例 |
|------|------|------|
| id | 系統識別碼 | "pat-001" |
| identifier | 身分識別（如身分證字號） | "A123456789" |
| name | 姓名 | "王小明" |
| gender | 性別 | "male" / "female" |
| birthDate | 出生日期 | "1990-05-15" |
| telecom | 聯絡方式（電話、Email） | "0912-345-678" |
| address | 地址 | "台北市信義區..." |
| maritalStatus | 婚姻狀態 | "married" / "single" |
| contact | 緊急聯絡人 | 配偶、父母等 |

### 生活比喻
就像你的「健保卡」上面記載的資訊：姓名、生日、身分證字號。

### 注意事項
- 一個人可以有多個 identifier（身分證字號、病歷號、護照號碼...）
- 一個人可以有多組 name（中文名、英文名）
- 一個人可以有多個 telecom（手機、家裡電話、Email）

---

## 二、Observation（觀察/量測）

### 用途
記錄任何「觀察」或「量測」的結果。這是 FHIR 裡最萬用的 Resource 之一。

### 可以記錄什麼？
- 抽血檢驗結果（血糖、膽固醇...）
- 生命徵象（血壓、心跳、體溫...）
- 身體量測（身高、體重、BMI...）
- 社會史（抽菸、喝酒...）

### 主要欄位

| 欄位 | 說明 | 範例 |
|------|------|------|
| id | 系統識別碼 | "obs-001" |
| status | 狀態 | "final"（已確認）/ "preliminary"（初步） |
| category | 分類 | "laboratory"（檢驗）/ "vital-signs"（生命徵象） |
| code | 檢查項目代碼 | 血糖 = LOINC 代碼 "15074-8" |
| subject | 哪個病人的 | 指向 Patient Resource |
| effectiveDateTime | 檢查時間 | "2024-01-15T10:30:00" |
| valueQuantity | 數值結果 | 數值 + 單位，如 "126 mg/dL" |
| interpretation | 解讀 | "H"（偏高）/ "L"（偏低）/ "N"（正常） |
| referenceRange | 參考範圍 | "70-100 mg/dL" |

### 生活比喻
就像你做完健康檢查拿到的那張報告，上面寫著：
- 血糖：126 mg/dL（偏高）參考值 70-100

### 重要觀念：LOINC 代碼
- **LOINC**（Logical Observation Identifiers Names and Codes）是國際通用的檢驗項目代碼
- 每個檢驗項目都有一個唯一的 LOINC 代碼
- 例如：空腹血糖 = 1558-6，飯後血糖 = 1521-4
- 這樣不管哪間醫院，用同一個代碼就知道是在講同一個檢查項目

---

## 三、MedicationRequest（用藥請求/處方）

### 用途
記錄醫生開給病人的處方。就是醫生在電腦上開的「藥單」。

### 主要欄位

| 欄位 | 說明 | 範例 |
|------|------|------|
| id | 系統識別碼 | "medrq-001" |
| status | 狀態 | "active"（有效）/ "completed"（已完成） |
| intent | 意圖 | "order"（醫令） |
| medicationCodeableConcept | 藥品 | 藥品名稱和代碼 |
| subject | 哪個病人 | 指向 Patient Resource |
| authoredOn | 開立日期 | "2024-01-15" |
| requester | 開立醫師 | 指向 Practitioner Resource |
| dosageInstruction | 用藥指示 | 劑量、頻率、途徑 |

### dosageInstruction（用藥指示）詳細說明

這是最複雜但也最重要的部分，記錄「怎麼吃藥」：

| 子欄位 | 說明 | 範例 |
|--------|------|------|
| text | 文字描述 | "每日三次，每次一顆，飯後服用" |
| timing | 頻率 | 每日3次 |
| route | 給藥途徑 | "oral"（口服） |
| doseAndRate | 劑量 | 500 mg |

### 生活比喻
就像你拿到的藥袋上印的：
- 藥品名稱：普拿疼 500mg
- 用法：每日三次，每次一顆
- 飯後服用
- 開立醫師：陳醫師

---

## 三個 Resource 如何串在一起？

讓我們用一個完整的看診情境來串聯：

```
情境：王小明去醫院看感冒，醫生幫他量體溫、開藥。

[Patient: 王小明]
    身分證：A123456789
    生日：1990-05-15
         |
         |
    [Observation: 體溫量測]          [MedicationRequest: 開藥]
    subject → 王小明                subject → 王小明
    code: 體溫                      medication: 普拿疼
    value: 38.5 度C                 dosage: 每日三次，每次一顆
    status: final                   requester: 陳醫師
    interpretation: 偏高             status: active
```

看到了嗎？
- Observation 的 `subject` 指向 Patient（這是誰的體溫）
- MedicationRequest 的 `subject` 也指向 Patient（這個藥開給誰）
- 這就是 Resource 之間的 **Reference（參照）**

---

## 本課重點整理

| Resource | 用途 | 就像... |
|----------|------|---------|
| Patient | 記錄病人資料 | 健保卡上的資訊 |
| Observation | 記錄檢查結果 | 健檢報告上的數值 |
| MedicationRequest | 記錄處方 | 藥袋上的資訊 |

1. 每個 Resource 都有固定的欄位結構
2. Resource 之間透過 Reference 互相連結
3. 檢驗項目用 LOINC 代碼來統一識別
4. 不需要背欄位，用到再查就好

---

## 小測驗

1. 如果要記錄病人的「血壓」，應該用哪個 Resource？
2. Patient 的 identifier 欄位可以放什麼？可以放多個嗎？
3. Observation 的 subject 欄位是做什麼用的？
4. MedicationRequest 的 dosageInstruction 記錄的是什麼？

---

> 下一課：第 04 課 — 什麼是 JSON？讀懂 FHIR 資料的格式
