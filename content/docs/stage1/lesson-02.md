---
title: "第 02 課：FHIR 核心概念 - Resource"
weight: 2
---

## Resource 是什麼？

上一課我們說 FHIR 像樂高積木，每塊積木就是一個 **Resource（資源）**。

**Resource 就是 FHIR 裡面「一筆資料」的基本單位。**

舉例：
- 一個「病人」= 一個 Patient Resource
- 一次「看診」= 一個 Encounter Resource
- 一筆「檢驗結果」= 一個 Observation Resource
- 一張「處方」= 一個 MedicationRequest Resource

每個 Resource 都有自己固定的結構和欄位。

---

## 用生活例子理解 Resource

想像你在填一張表格：

### 「病人基本資料表」（Patient Resource）

| 欄位名稱 | 填寫內容 | 說明 |
|---------|---------|------|
| id | 12345 | 系統給的編號 |
| name | 王小明 | 病人姓名 |
| gender | male | 性別 |
| birthDate | 1990-05-15 | 出生日期 |
| telecom | 0912-345-678 | 聯絡電話 |
| address | 台北市信義區... | 住址 |

這張表格就是一個 Resource。FHIR 幫你定義好了這張表格有哪些欄位、每個欄位該填什麼格式。

---

## FHIR 有多少種 Resource？

FHIR 定義了大約 **150 種** Resource，但你不需要全部學。

常用的大概只有 **20-30 種**，而且最核心的只有以下幾個：

### 最常用的 Resource 分類

#### 1. 人物相關
| Resource | 中文 | 用途 |
|----------|------|------|
| Patient | 病人 | 記錄病人基本資料 |
| Practitioner | 醫事人員 | 記錄醫師、護理師等 |
| Organization | 機構 | 記錄醫院、診所資訊 |

#### 2. 就醫相關
| Resource | 中文 | 用途 |
|----------|------|------|
| Encounter | 就醫事件 | 記錄一次看診 |
| Condition | 病況/診斷 | 記錄病人的診斷 |
| Procedure | 處置 | 記錄手術、治療等 |

#### 3. 檢驗相關
| Resource | 中文 | 用途 |
|----------|------|------|
| Observation | 觀察/量測 | 記錄檢驗值、生命徵象 |
| DiagnosticReport | 診斷報告 | 記錄完整檢驗報告 |

#### 4. 用藥相關
| Resource | 中文 | 用途 |
|----------|------|------|
| Medication | 藥品 | 記錄藥品資訊 |
| MedicationRequest | 用藥請求 | 記錄處方（醫令） |

#### 5. 文件相關
| Resource | 中文 | 用途 |
|----------|------|------|
| Composition | 組成 | 組合一份完整文件 |
| Bundle | 組合包 | 把多個 Resource 打包在一起 |

---

## 每個 Resource 的共同結構

不管是哪種 Resource，都有以下共同的部分：

```
一個 Resource 的組成：
+---------------------------+
|  1. Resource Type（類型）  |  --> 這是什麼資源？Patient？Observation？
|  2. id（識別碼）           |  --> 這筆資料的唯一編號
|  3. meta（後設資料）       |  --> 最後更新時間、版本號等
|  4. 各種欄位              |  --> 依類型不同，有不同的欄位
+---------------------------+
```

---

## 用「戶口名簿」來比喻

你可以把 FHIR 想成一個超大的「戶口名簿系統」：

- **Patient** = 戶口名簿上每個人的基本資料頁
- **Encounter** = 每次去戶政事務所辦事的紀錄
- **Observation** = 健康檢查的量測結果
- **MedicationRequest** = 醫生開的藥單

每一頁都有固定的格式，所以任何戶政事務所（醫院系統）都看得懂。

---

## Resource 之間可以互相連結

這是 FHIR 很強大的地方：Resource 之間可以「指向」彼此。

```
[Patient: 王小明]
       |
       |--- 這個病人有一次看診 ---> [Encounter: 2024/01/15 門診]
       |                                    |
       |                                    |--- 這次看診的診斷 ---> [Condition: 感冒]
       |                                    |
       |                                    |--- 這次開的藥 ---> [MedicationRequest: 普拿疼]
       |
       |--- 這個病人的檢驗 ---> [Observation: 血壓 120/80]
```

這種連結方式叫做 **Reference（參照）**，之後的課程會詳細教。

---

## 本課重點整理

1. **Resource** 是 FHIR 的基本單位，就像一張標準化的表格
2. FHIR 有約 150 種 Resource，但常用的只有 20-30 種
3. 每個 Resource 都有固定的結構：類型、ID、後設資料、欄位
4. Resource 之間可以透過 Reference 互相連結
5. 你不需要背所有 Resource，用到再查就好

---

## 小測驗

1. 如果要記錄一個「病人的基本資料」，應該用哪個 Resource？
2. 如果要記錄一次「抽血的檢驗結果」，應該用哪個 Resource？
3. 如果要記錄「醫生開的處方」，應該用哪個 Resource？
4. Resource 之間互相連結的機制叫什麼？

---

> 下一課：第 03 課 — 認識最常用的 Resource：Patient、Observation、MedicationRequest
