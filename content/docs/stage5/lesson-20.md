---
title: "第 20 課：架設 HAPI FHIR Server"
weight: 20
---

## 為什麼要自己架 Server？

到目前為止，我們都是用公開的測試伺服器（hapi.fhir.org）。但它有幾個問題：

| 問題 | 說明 |
|------|------|
| 資料會被別人看到 | 公開伺服器，任何人都能存取 |
| 資料可能被刪除 | 別人可以 DELETE 你的資料 |
| 不穩定 | 公開伺服器有時候會慢或當機 |
| 無法客製化 | 不能設定自己的 Profile 驗證規則 |

**架設自己的 FHIR Server，你就有完整的控制權。**

---

## HAPI FHIR 是什麼？

**HAPI FHIR** 是目前最成熟、最多人用的開源 FHIR 伺服器。

| 項目 | 內容 |
|------|------|
| 語言 | Java |
| 授權 | Apache 2.0（免費開源） |
| 支援版本 | FHIR R4、R5 |
| 特色 | 功能齊全、社群活躍、文件豐富 |
| 使用者 | 全球眾多醫院和醫療軟體公司 |

好消息是：**你不需要會 Java 就能架設它。** 我們用 Docker 一鍵部署。

---

## 方法一：用 Docker 架設（推薦，最簡單）

### 什麼是 Docker？

Docker 就像一個「應用程式的便當盒」。別人已經把 HAPI FHIR Server 打包好了，你只要「打開便當盒」就能用。

### 步驟 1：安裝 Docker Desktop

1. 前往 Docker 官網：`https://www.docker.com/products/docker-desktop/`
2. 下載 **Docker Desktop for Windows**
3. 安裝（過程中可能需要重新開機）
4. 安裝完成後啟動 Docker Desktop
5. 等待左下角顯示綠色的 **Engine running**

### 步驟 2：一行指令啟動 HAPI FHIR Server

打開 PowerShell（在 Windows 搜尋列輸入 "PowerShell"），貼上以下指令：

```powershell
docker run -d -p 8080:8080 --name hapi-fhir hapiproject/hapi:latest
```

### 這行指令的意思

| 部分 | 說明 |
|------|------|
| `docker run` | 啟動一個 Docker 容器 |
| `-d` | 在背景執行 |
| `-p 8080:8080` | 把電腦的 8080 埠對應到容器的 8080 埠 |
| `--name hapi-fhir` | 幫這個容器取名為 hapi-fhir |
| `hapiproject/hapi:latest` | 使用 HAPI FHIR 的最新版映像檔 |

### 步驟 3：等待啟動

第一次執行需要下載映像檔（約 500MB），需要幾分鐘。

可以用以下指令查看啟動進度：
```powershell
docker logs -f hapi-fhir
```

看到以下訊息表示啟動成功：
```
Started Application in XX seconds
```

按 `Ctrl + C` 退出日誌查看。

### 步驟 4：驗證

打開瀏覽器，輸入：
```
http://localhost:8080/fhir/Patient?_count=0&_format=json
```

如果看到一個 Bundle（即使 total 是 0），就表示你的 FHIR Server 已經成功運行！

---

## 常用的 Docker 管理指令

```powershell
# 查看正在執行的容器
docker ps

# 停止 HAPI FHIR Server
docker stop hapi-fhir

# 重新啟動
docker start hapi-fhir

# 刪除容器（資料會消失！）
docker rm hapi-fhir

# 查看日誌
docker logs hapi-fhir
```

---

## 方法二：帶資料庫的正式部署（Docker Compose）

方法一的資料存在容器裡，容器刪除後資料就沒了。正式使用時，建議搭配資料庫。

### 步驟 1：建立設定檔

在 `D:\FHIR\hapi-server\` 資料夾下建立 `docker-compose.yml`：

```yaml
version: "3.8"

services:
  hapi-fhir:
    image: hapiproject/hapi:latest
    container_name: hapi-fhir
    ports:
      - "8080:8080"
    environment:
      - spring.datasource.url=jdbc:postgresql://db:5432/hapi
      - spring.datasource.username=admin
      - spring.datasource.password=admin
      - spring.datasource.driverClassName=org.postgresql.Driver
      - spring.jpa.properties.hibernate.dialect=ca.uhn.fhir.jpa.model.dialect.HapiFhirPostgresDialect
      - hapi.fhir.fhir_version=R4
      - hapi.fhir.allow_multiple_delete=true
      - hapi.fhir.allow_external_references=true
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15
    container_name: hapi-fhir-db
    environment:
      - POSTGRES_DB=hapi
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=admin
    volumes:
      - hapi-data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  hapi-data:
```

### 步驟 2：啟動

在 PowerShell 中切到該資料夾，執行：
```powershell
cd D:\FHIR\hapi-server
docker compose up -d
```

### 步驟 3：驗證

同樣打開 `http://localhost:8080/fhir/Patient?_count=0&_format=json`

### 優勢

- 資料存在 PostgreSQL 資料庫中，不會因為容器重啟而消失
- `hapi-data` 是持久化的卷（volume），即使刪除容器也能保留

---

## 更新 Postman 的環境設定

現在你有兩個伺服器了：

| 環境 | base_url |
|------|----------|
| 公開測試伺服器 | `https://hapi.fhir.org/baseR4` |
| 本機伺服器 | `http://localhost:8080/fhir` |

在 Postman 中新增一個環境：

1. Environments → **+** 新增
2. 命名：**「本機 FHIR Server」**
3. 變數：

   | Variable | Value |
   |----------|-------|
   | base_url | `http://localhost:8080/fhir` |

4. 儲存

切換環境後，你之前的所有請求都能直接在本機伺服器上使用。

---

## 在本機 Server 上測試

### 測試 1：新增一個 TW Core Patient

```
POST http://localhost:8080/fhir/Patient
Content-Type: application/fhir+json
```

Body 用第 17 課的完整 TW Core Patient JSON。

### 測試 2：用 Transaction Bundle 建立完整門診紀錄

```
POST http://localhost:8080/fhir
Content-Type: application/fhir+json
```

Body 用第 19 課情境一的完整 Transaction Bundle。

### 測試 3：搜尋你的資料

```
GET http://localhost:8080/fhir/Patient?_format=json
GET http://localhost:8080/fhir/Observation?_format=json
GET http://localhost:8080/fhir/Condition?_format=json
```

---

## HAPI FHIR 的 Web 管理介面

HAPI FHIR Server 內建了一個網頁介面：

打開瀏覽器：`http://localhost:8080/`

你可以在這裡：
- 瀏覽所有 Resource 類型
- 搜尋資料
- 查看伺服器的 CapabilityStatement（支援哪些功能）
- 新增/修改/刪除資料

---

## 常見問題排解

### 問題 1：8080 埠被佔用

```
Error: port is already allocated
```

解決：改用其他埠，例如 8888：
```powershell
docker run -d -p 8888:8080 --name hapi-fhir hapiproject/hapi:latest
```

然後用 `http://localhost:8888/fhir` 存取。

### 問題 2：Docker 沒有啟動

```
Error: Cannot connect to the Docker daemon
```

解決：確認 Docker Desktop 已經啟動（系統匣有鯨魚圖示）。

### 問題 3：記憶體不足

HAPI FHIR 預設需要較多記憶體。可以限制：
```powershell
docker run -d -p 8080:8080 --name hapi-fhir -e JAVA_OPTS="-Xmx1g" hapiproject/hapi:latest
```

`-Xmx1g` 表示最多使用 1GB 記憶體。

### 問題 4：想清空所有資料重來

```powershell
docker stop hapi-fhir
docker rm hapi-fhir
# 重新執行 docker run 指令
```

---

## 本課重點整理

1. **HAPI FHIR** 是最成熟的開源 FHIR Server
2. 用 **Docker** 一行指令就能架設
3. 正式使用建議搭配 **PostgreSQL** 資料庫（Docker Compose）
4. 本機伺服器網址：`http://localhost:8080/fhir`
5. 記得在 Postman 新增本機環境
6. HAPI FHIR 內建 Web 管理介面

---

## 動手做

1. 安裝 Docker Desktop
2. 用 `docker run` 啟動 HAPI FHIR Server
3. 在 Postman 中切換到本機環境
4. POST 一個 Patient 到本機 Server
5. GET 確認資料建立成功
6. 打開 `http://localhost:8080/` 看管理介面

---

> 下一課：第 21 課 — 完整情境演練：門診就醫紀錄
