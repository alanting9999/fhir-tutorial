---
title: "第 17 課：台灣 Patient Profile"
weight: 17
---

## 本課目標

學會建立一筆**完全符合台灣規範**的病人資料，包含：
- 身分證字號
- 居留證號碼
- 病歷號
- 中文姓名
- 健保相關資訊

---

## 一、Identifier（身分識別碼）— 最重要的欄位

在台灣，一個病人可能有多種識別碼：

| 識別碼類型 | 範例 | 誰會有 |
|-----------|------|--------|
| 身分證字號 | A123456789 | 本國人 |
| 居留證號碼 | AB12345678 | 外國人 |
| 護照號碼 | 123456789 | 旅客/無證件外國人 |
| 病歷號 | MRN-20240001 | 在該醫院有就醫紀錄的人 |
| 健保卡號 | 0000-1234-5678 | 有健保的人 |

### 身分證字號的 FHIR 寫法

```json
{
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
        ],
        "text": "身分證字號"
      },
      "system": "http://www.moi.gov.tw/twid",
      "value": "A123456789"
    }
  ]
}
```

### 各欄位解說

| 欄位 | 值 | 說明 |
|------|---|------|
| `use` | `"official"` | 官方身分證件 |
| `type.coding.system` | `"http://terminology.hl7.org/CodeSystem/v2-0203"` | HL7 定義的識別碼類型代碼系統 |
| `type.coding.code` | `"NNxxx"` | 國家個人識別碼 |
| `system` | `"http://www.moi.gov.tw/twid"` | 台灣內政部身分證字號系統 |
| `value` | `"A123456789"` | 實際的身分證字號 |

### 居留證號碼的寫法

```json
{
  "use": "official",
  "type": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code": "PRC",
        "display": "Permanent Resident Card Number"
      }
    ],
    "text": "居留證號碼"
  },
  "system": "http://www.immigration.gov.tw/arc",
  "value": "AB12345678"
}
```

### 病歷號的寫法

```json
{
  "use": "usual",
  "type": {
    "coding": [
      {
        "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
        "code": "MR",
        "display": "Medical Record Number"
      }
    ],
    "text": "病歷號"
  },
  "system": "https://www.ntuhosp.org.tw",
  "value": "MRN-20240001"
}
```

注意：
- `system` 放的是**醫院的識別網址**（每間醫院不同）
- `use` 是 `"usual"`（慣用）而不是 `"official"`（官方）
- `type.code` 是 `"MR"`（Medical Record）

---

## 二、Name（姓名）

### 台灣的姓名寫法

```json
{
  "name": [
    {
      "use": "official",
      "text": "王小明",
      "family": "王",
      "given": ["小明"]
    },
    {
      "use": "usual",
      "text": "Wang, Xiao-Ming"
    }
  ]
}
```

| 欄位 | 說明 |
|------|------|
| `use: "official"` | 正式名稱 |
| `text` | 完整姓名的文字表示（最重要，一定要填） |
| `family` | 姓氏 |
| `given` | 名字（陣列，因為有些人有 middle name） |

### 注意事項

- `text` 是最基本的，一定要填
- `family` 和 `given` 是結構化的拆分，建議填但不強制
- 可以同時有中文名和英文名（用不同的 `use`）

---

## 三、Gender（性別）

```json
{
  "gender": "male"
}
```

在 TW Core 中，gender 是**必填**欄位，只能填以下四個值：

| 值 | 中文 |
|----|------|
| `male` | 男性 |
| `female` | 女性 |
| `other` | 其他 |
| `unknown` | 未知 |

注意：FHIR 的 gender 是「行政性別」（Administrative Gender），不是生理性別。

---

## 四、BirthDate（出生日期）

```json
{
  "birthDate": "1990-05-15"
}
```

格式：`YYYY-MM-DD`

也可以只填到年或月：
- `"1990"` — 只知道年份
- `"1990-05"` — 知道年月，不確定日

---

## 五、Telecom（聯絡方式）

```json
{
  "telecom": [
    {
      "system": "phone",
      "value": "0912-345-678",
      "use": "mobile"
    },
    {
      "system": "phone",
      "value": "02-2345-6789",
      "use": "home"
    },
    {
      "system": "email",
      "value": "wang.xiaoming@example.com",
      "use": "work"
    }
  ]
}
```

### system 的可選值

| system | 說明 |
|--------|------|
| `phone` | 電話 |
| `fax` | 傳真 |
| `email` | 電子郵件 |
| `url` | 網址 |

### use 的可選值

| use | 說明 |
|-----|------|
| `home` | 家裡 |
| `work` | 工作 |
| `mobile` | 手機 |
| `temp` | 臨時 |

---

## 六、Address（地址）

### 台灣地址的結構化寫法

```json
{
  "address": [
    {
      "use": "home",
      "type": "both",
      "text": "110台北市信義區松仁路100號5樓",
      "line": ["松仁路100號5樓"],
      "city": "台北市",
      "district": "信義區",
      "postalCode": "110",
      "country": "TW"
    }
  ]
}
```

| 欄位 | 說明 | 範例 |
|------|------|------|
| `text` | 完整地址文字 | 最重要，一定要填 |
| `line` | 路/街/巷/弄/號/樓 | 陣列格式 |
| `city` | 縣市 | 台北市、新北市... |
| `district` | 鄉鎮市區 | 信義區、板橋區... |
| `postalCode` | 郵遞區號 | 110、220... |
| `country` | 國家代碼 | TW |

### 台灣地址的特殊考量

台灣地址的層級：
```
國家（TW） > 縣市（city） > 鄉鎮市區（district） > 路街巷弄號樓（line）
```

對應到 FHIR 的欄位：
```
country = "TW"
city = "台北市"        (state/province 在台灣不適用)
district = "信義區"
line = ["松仁路100號5樓"]
postalCode = "110"
```

---

## 七、完整的 TW Core Patient 範例

把以上所有欄位組合起來：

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
            "code": "NNxxx",
            "display": "National Person Identifier"
          }
        ],
        "text": "身分證字號"
      },
      "system": "http://www.moi.gov.tw/twid",
      "value": "A123456789"
    },
    {
      "use": "usual",
      "type": {
        "coding": [
          {
            "system": "http://terminology.hl7.org/CodeSystem/v2-0203",
            "code": "MR",
            "display": "Medical Record Number"
          }
        ],
        "text": "病歷號"
      },
      "system": "https://www.ntuhosp.org.tw",
      "value": "MRN-20240001"
    }
  ],
  "active": true,
  "name": [
    {
      "use": "official",
      "text": "王小明",
      "family": "王",
      "given": ["小明"]
    }
  ],
  "telecom": [
    {
      "system": "phone",
      "value": "0912-345-678",
      "use": "mobile"
    },
    {
      "system": "email",
      "value": "wang.xiaoming@example.com"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "address": [
    {
      "use": "home",
      "text": "110台北市信義區松仁路100號5樓",
      "line": ["松仁路100號5樓"],
      "city": "台北市",
      "district": "信義區",
      "postalCode": "110",
      "country": "TW"
    }
  ],
  "communication": [
    {
      "language": {
        "coding": [
          {
            "system": "urn:ietf:bcp:47",
            "code": "zh-TW",
            "display": "Chinese (Taiwan)"
          }
        ],
        "text": "中文"
      }
    }
  ]
}
```

---

## 常見的 Identifier Type 代碼對照

| 代碼 | 全名 | 台灣用途 |
|------|------|---------|
| `NNxxx` | National Person Identifier | 身分證字號 |
| `PRC` | Permanent Resident Card Number | 居留證號碼 |
| `PPN` | Passport Number | 護照號碼 |
| `MR` | Medical Record Number | 病歷號 |
| `MB` | Member Number | 健保卡號 |
| `NPI` | National Provider Identifier | 醫事人員識別碼 |

---

## Postman 實作練習

### 練習 1：POST 一筆 TW Core Patient

用上面的完整範例 JSON，POST 到測試伺服器：
```
POST {{base_url}}/Patient
```

### 練習 2：用身分證字號搜尋

```
GET {{base_url}}/Patient?identifier=http://www.moi.gov.tw/twid|A123456789&_format=json
```

### 練習 3：用病歷號搜尋

```
GET {{base_url}}/Patient?identifier=https://www.ntuhosp.org.tw|MRN-20240001&_format=json
```

---

## 本課重點整理

1. 身分證字號用 `identifier`，system 為 `http://www.moi.gov.tw/twid`
2. 病歷號的 system 是各醫院自己的識別網址
3. `name.text` 一定要填完整姓名
4. `gender` 必填，只有四個選項
5. 台灣地址用 `city`（縣市）+ `district`（鄉鎮市區）+ `line`（路街巷弄號）
6. `communication.language` 可以標示病人使用的語言

---

> 下一課：第 18 課 — 台灣健保代碼與 ICD-10 對接
