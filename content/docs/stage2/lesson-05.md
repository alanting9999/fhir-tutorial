---
title: "第 05 課：認識 API 和 RESTful"
weight: 5
---

## 什麼是 API？

**API = Application Programming Interface（應用程式介面）**

聽起來很複雜？用白話文說：

> API 就是「兩個系統之間溝通的窗口」。

### 生活比喻：餐廳點餐

```
你（客人）  →  服務生（API）  →  廚房（伺服器/系統）
  |                |                    |
  | 我要一碗牛肉麵  |  把訂單送到廚房     |  煮牛肉麵
  |                |                    |
  |  牛肉麵來了！   |  把餐點送回來       |  做好了
```

- 你不需要走進廚房自己煮
- 你只要「告訴服務生你要什麼」
- 服務生幫你跟廚房溝通
- 廚房把結果做好，透過服務生給你

**API 就是那個服務生。**

在醫療情境裡：
- 你的系統（客人）想要病人資料
- FHIR API（服務生）接收你的請求
- 醫院的資料庫（廚房）把資料找出來
- 透過 API 把資料回傳給你

---

## 什麼是 RESTful？

**REST = Representational State Transfer**

這是一種 API 的「設計風格」。你不需要知道理論，只要知道：

> RESTful API 就是「用網址（URL）來存取資料」。

### 就像你在瀏覽器輸入網址

你在瀏覽器輸入 `https://www.google.com`，就會看到 Google 首頁。

同樣的道理，你輸入一個 FHIR 伺服器的網址，就能「拿到」醫療資料。

例如：
```
https://hapi.fhir.org/baseR4/Patient/123
```

這個網址的意思是：「去 FHIR 伺服器上，找 Patient（病人）編號 123 的資料」

---

## RESTful 的四個基本動作

RESTful API 只有四個基本動作，對應到你日常的操作：

| HTTP 動作 | 意思 | 生活比喻 |
|----------|------|---------|
| **GET** | 讀取/查詢資料 | 去圖書館「借」一本書來看 |
| **POST** | 新增資料 | 在圖書館「捐」一本新書 |
| **PUT** | 更新資料 | 把書的資料「改」正確 |
| **DELETE** | 刪除資料 | 把書從圖書館「下架」 |

### 實際的 FHIR API 範例

假設 FHIR 伺服器在 `https://fhir-server.example.com/`

| 動作 | 網址 | 意思 |
|------|------|------|
| GET | `/Patient/123` | 讀取編號 123 的病人資料 |
| GET | `/Patient` | 讀取所有病人資料 |
| GET | `/Patient?name=王小明` | 搜尋名叫王小明的病人 |
| POST | `/Patient` | 新增一個病人 |
| PUT | `/Patient/123` | 更新編號 123 的病人資料 |
| DELETE | `/Patient/123` | 刪除編號 123 的病人 |

---

## FHIR 的 URL 結構

```
https://伺服器網址/Resource類型/Resource ID
```

拆解範例：

```
https://hapi.fhir.org/baseR4/Patient/123
|___________________________|  |_____|  |_|
        伺服器網址            Resource   ID
                              類型
```

### 常見的 URL 模式

```
基本讀取一筆：
GET [伺服器]/Patient/123

讀取所有：
GET [伺服器]/Patient

條件搜尋：
GET [伺服器]/Patient?name=王小明
GET [伺服器]/Observation?patient=123
GET [伺服器]/Observation?code=15074-8

組合搜尋（用 & 連接多個條件）：
GET [伺服器]/Observation?patient=123&code=15074-8
```

---

## 什麼是 HTTP 狀態碼？

當你送出請求後，伺服器會回傳一個「狀態碼」告訴你結果：

| 狀態碼 | 意思 | 比喻 |
|--------|------|------|
| **200** | 成功 | 「好的，資料給你」 |
| **201** | 新增成功 | 「好的，已經幫你建好了」 |
| **400** | 請求格式錯誤 | 「你寫的我看不懂」 |
| **404** | 找不到 | 「沒有這筆資料」 |
| **500** | 伺服器錯誤 | 「我這邊壞了，不是你的問題」 |

你在瀏覽網頁時看到「404 Not Found」就是這個意思。

---

## 實際操作：用瀏覽器試試看

你現在就可以打開瀏覽器，輸入以下網址試試：

### 1. 查看一個測試病人
```
https://hapi.fhir.org/baseR4/Patient?_count=3&_format=json
```

這個網址的意思：
- `hapi.fhir.org/baseR4` = HAPI 的公開測試伺服器
- `/Patient` = 我要看 Patient 資源
- `?_count=3` = 只給我 3 筆
- `&_format=json` = 用 JSON 格式回傳

你會看到一堆 JSON 資料，雖然看起來很多，但你已經學過 JSON 了，試著找出裡面的 name、gender、birthDate。

### 2. 搜尋特定名字的病人
```
https://hapi.fhir.org/baseR4/Patient?name=Smith&_count=3&_format=json
```

### 3. 查看一筆 Observation
```
https://hapi.fhir.org/baseR4/Observation?_count=1&_format=json
```

---

## 請求和回應的完整流程

```
你的請求（Request）：
+----------------------------------+
| GET /Patient/123                 |  ← 我要讀取病人 123 的資料
| Host: hapi.fhir.org/baseR4      |  ← 伺服器網址
| Accept: application/fhir+json   |  ← 我要 JSON 格式
+----------------------------------+

           ↓ 送出請求

伺服器的回應（Response）：
+----------------------------------+
| HTTP/1.1 200 OK                  |  ← 成功！
| Content-Type: application/json   |  ← 回傳 JSON
|                                  |
| {                                |
|   "resourceType": "Patient",     |
|   "id": "123",                   |
|   "name": [...],                 |
|   ...                            |
| }                                |
+----------------------------------+
```

---

## 本課重點整理

1. **API** 是系統之間溝通的窗口（像餐廳的服務生）
2. **RESTful** 是一種 API 設計風格，用「網址」存取資料
3. 四個基本動作：**GET**（讀）、**POST**（新增）、**PUT**（改）、**DELETE**（刪）
4. FHIR 的 URL 結構：`伺服器/Resource類型/ID`
5. 用 `?` 加搜尋條件，用 `&` 連接多個條件
6. HTTP 狀態碼告訴你結果：200 成功、404 找不到、500 伺服器壞了

---

## 小測驗

1. 如果你想「讀取」病人編號 456 的資料，應該用什麼 HTTP 動作和什麼 URL？
2. 如果你想搜尋所有名叫「李大華」的病人，URL 要怎麼寫？
3. 伺服器回傳 404 是什麼意思？
4. 試著用瀏覽器打開 `https://hapi.fhir.org/baseR4/Patient?_count=1&_format=json`，你看到了什麼？

---

> 下一課：第 06 課 — 安裝 Postman：你的 API 測試工具
