---
title: "第 09 課：修改和刪除資料（PUT / DELETE）"
weight: 9
---

## 回顧四個動作

| 動作 | 用途 | 已學過？ |
|------|------|---------|
| GET | 讀取/搜尋 | 第 07 課 |
| POST | 新增 | 第 08 課 |
| **PUT** | **更新（修改）** | **本課** |
| **DELETE** | **刪除** | **本課** |

---

## 一、PUT — 更新資料

### PUT 的意思

「我要把這筆資料**整個替換**成新的版本。」

### 重要觀念：PUT 是「整個替換」

PUT 不是「只改某個欄位」，而是「我給你一份完整的新資料，你把舊的整個換掉」。

這意味著：
- 你必須送出**完整的 Resource**（不能只送要改的欄位）
- 如果你少了某個欄位，那個欄位就會消失

### 實作：修改病人的電話號碼

假設王小明換了手機號碼，我們要更新他的資料。

#### 步驟 1：先 GET 取得目前的完整資料

```
GET {{base_url}}/Patient/4735281
```

把回傳的整個 JSON 複製下來。

#### 步驟 2：修改需要改的部分

在複製的 JSON 中，找到 `telecom` 部分，改成新的號碼：

```json
{
  "resourceType": "Patient",
  "id": "4735281",
  "name": [
    {
      "use": "official",
      "family": "王",
      "given": ["小明"],
      "text": "王小明"
    }
  ],
  "gender": "male",
  "birthDate": "1990-05-15",
  "telecom": [
    {
      "system": "phone",
      "value": "0987-654-321",
      "use": "mobile"
    },
    {
      "system": "email",
      "value": "xiaoming.new@example.com"
    }
  ],
  "address": [
    {
      "use": "home",
      "text": "台北市信義區松仁路100號",
      "city": "台北市",
      "district": "信義區",
      "line": ["松仁路100號"]
    }
  ]
}
```

#### 步驟 3：用 PUT 送出

1. 動作選 **PUT**
2. 網址（**必須指定 ID**）：
   ```
   {{base_url}}/Patient/4735281
   ```
3. Headers：`Content-Type: application/fhir+json`
4. Body：貼上修改後的完整 JSON
5. 點 **Send**

#### 觀察回應

```json
{
  "resourceType": "Patient",
  "id": "4735281",
  "meta": {
    "versionId": "2",          ← 版本號從 1 變成 2 了！
    "lastUpdated": "2024-01-16T..."  ← 更新時間也變了
  },
  ...
}
```

注意：
- **狀態碼：200 OK**（更新成功）
- `versionId` 從 `"1"` 變成 `"2"`
- `lastUpdated` 也更新了

---

## PUT 和 POST 的差異

| | POST | PUT |
|---|------|-----|
| 用途 | 新增 | 更新 |
| 網址 | `/Patient`（不指定 ID） | `/Patient/123`（必須指定 ID） |
| 資料 | 不需要包含 id | 必須包含完整資料 |
| 成功狀態碼 | 201 Created | 200 OK |
| ID 由誰決定 | 伺服器自動給 | 你指定 |

---

## 二、DELETE — 刪除資料

### DELETE 的意思

「請把這筆資料刪掉。」

### 實作：刪除一筆 Observation

假設你想刪除之前建立的那筆血糖檢驗：

1. 動作選 **DELETE**
2. 網址：
   ```
   {{base_url}}/Observation/{你的Observation ID}
   ```
3. 不需要 Body（刪除不用附資料）
4. 點 **Send**

### 觀察回應

- **狀態碼：200 OK** 或 **204 No Content**（刪除成功）
- 回應可能是空的，或是一個 OperationOutcome 告訴你成功了

### 驗證：確認刪除成功

用 GET 再查一次：
```
GET {{base_url}}/Observation/{同一個ID}
```

你會看到：
- **狀態碼：410 Gone**（已經被刪除了）

---

## FHIR 的刪除其實是「軟刪除」

重要觀念：FHIR 的 DELETE 通常不是真的把資料從資料庫裡移除，而是**標記為已刪除**。

這是因為在醫療領域，資料的追溯性很重要。就算刪除了，還是要能查到「曾經有過這筆資料，後來被刪除了」。

---

## 三、PATCH — 局部更新（補充）

除了 PUT 的「整個替換」，FHIR 也支援 **PATCH**，可以只更新某幾個欄位。

但 PATCH 比較複雜，而且不是所有 FHIR 伺服器都支援，所以初學階段先用 PUT 就好。

知道有 PATCH 這個東西就行，等你更熟練了再學。

---

## 完整的 CRUD 操作對照表

CRUD 是資料操作的四個基本動作：

| CRUD | HTTP 動作 | FHIR 操作 | 網址格式 |
|------|----------|-----------|---------|
| **C**reate（新增） | POST | create | `POST /Patient` |
| **R**ead（讀取） | GET | read / search | `GET /Patient/123` |
| **U**pdate（更新） | PUT | update | `PUT /Patient/123` |
| **D**elete（刪除） | DELETE | delete | `DELETE /Patient/123` |

這四個動作幾乎涵蓋了你對資料的所有操作。

---

## 實務上的注意事項

### 1. 不是每個伺服器都允許所有操作

有些 FHIR 伺服器可能只允許 GET（只讀），不允許你 POST 或 DELETE。這是基於安全考量。

### 2. 權限控制

真正的醫療系統會有權限控制：
- 醫師可能只能修改自己的病人
- 護理師可能只能新增 Observation
- 病人自己可能只能 GET 自己的資料

### 3. 更新前先讀取

更新（PUT）之前，一定要先 GET 最新版本。因為可能有其他人在你之前已經改過了。

---

## 本課重點整理

1. **PUT** = 整個替換，必須送完整的 Resource
2. **DELETE** = 標記刪除（軟刪除），不是真的消失
3. PUT 的網址必須指定 ID，POST 不用
4. 更新前一定要先 GET 最新版本
5. CRUD 四大操作 = POST / GET / PUT / DELETE

---

## 練習清單

1. GET 你之前建立的 Patient，複製完整 JSON
2. 修改地址為「新北市板橋區文化路一段100號」
3. PUT 送出更新，確認 versionId 有增加
4. 建立一個新的 Observation（可以是體溫 37.2 度）
5. DELETE 刪除那筆 Observation
6. GET 確認刪除成功（應該看到 410 Gone）

---

> 下一課：第 10 課 — 搜尋功能：用參數篩選資料
