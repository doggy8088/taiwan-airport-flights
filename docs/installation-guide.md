# 台灣國內航班即時監控 — 安裝手冊

本文件說明如何從零開始重建本專案的正式環境。內容涵蓋 Azure Blob Storage、GitHub Pages 前端、Cloudflare Worker 輪詢，以及 GitHub Secrets 與驗證流程。

- **Worker 的深入說明**（含本機測試、日誌、疑難排解細節）請見 [cloudflare-workers-setup.md](cloudflare-workers-setup.md)。
- **輪詢腳本 `poll-flight-to-azure.mjs` 的使用方式**請見 [poll-flight-to-azure.md](poll-flight-to-azure.md)。
- **航班資料欄位定義**請見 [airports/penghu/flight-data-schema.md](airports/penghu/flight-data-schema.md)。

---

## 目錄

1. [系統架構](#系統架構)
2. [前置需求](#前置需求)
3. [步驟一：Azure Blob Storage](#步驟一azure-blob-storage)
4. [步驟二：前端 GitHub Pages](#步驟二前端-github-pages)
5. [步驟三：Cloudflare Worker](#步驟三cloudflare-worker)
6. [步驟四：GitHub Secrets 總表](#步驟四github-secrets-總表)
7. [驗證清單](#驗證清單)
8. [日常維運](#日常維運)
9. [疑難排解](#疑難排解)
10. [附錄 A：雲端資源清單](#附錄-a雲端資源清單)
11. [附錄 B：已知限制](#附錄-b已知限制)

---

## 系統架構

```text
                    ┌──────────────────────────────┐
  使用者瀏覽器 ───▶ │ GitHub Pages（靜態前端）      │
                    │ taiwan-airport-flights.       │
                    │ gh.miniasp.com                │
                    └──────────────┬───────────────┘
                                   │ 讀取 JSONP（匿名，公開 blob）
                                   ▼
                    ┌──────────────────────────────┐
                    │ Azure Blob Storage           │
                    │ flight-data/                 │
                    │   data-penghu.jsonp          │
                    │   logs/<date>/run-*.log      │
                    └──────────────▲───────────────┘
                                   │ 每分鐘覆寫（SAS 授權）
                    ┌──────────────┴───────────────┐
                    │ Cloudflare Worker            │
                    │ taiwan-airport-flights       │
                    │ Cron: * * * * *              │
                    │ 台北時間 07:00–22:59 執行    │
                    └──────────────┬───────────────┘
                                   │ 抓取 HTML
                                   ▼
                    澎湖馬公機場航班頁（mkport.gov.tw）
```

**資料流重點：**

- 前端是純靜態頁面，**不經過任何後端伺服器**，直接向 Azure Blob 取得 JSONP。
- 因此 `flight-data` 容器的公開層級必須是 `Blob`，否則前端無法匿名讀取。
- 資料由 Cloudflare Worker 每分鐘覆寫一次；Worker 僅在台北時間 07:00–22:59 執行。

---

## 前置需求

| 項目 | 需求 |
|---|---|
| Node.js | 20.x（CI 使用 `node-version: '20'`） |
| Git | 可推送至 GitHub repo |
| GitHub | repo 管理權限（Settings、Secrets） |
| Azure | 可建立儲存體帳號的訂閱；操作者需具備 `Storage Blob Data Contributor` 角色才能建立容器與產生 SAS |
| Cloudflare | 帳號（免費方案即可），需可建立 Worker 與 API Token |
| 網路 | 可連線 `mkport.gov.tw`、`*.blob.core.windows.net`、`api.cloudflare.com` |

**建議工具：**

```bash
node --version          # 應為 v20.x
gh --version            # GitHub CLI（設定 Secrets / 查詢 Pages 狀態）
az --version            # Azure CLI
npx wrangler --version  # Cloudflare Wrangler（可透過 npx 臨時使用）
```

> **PowerShell 使用者**：本文指令以 bash 撰寫。若在 Windows PowerShell 執行，`export VAR=value` 請改為 `$env:VAR = "value"`，其餘 `npm`、`gh`、`az`、`npx` 指令相同。

---

## 步驟一：Azure Blob Storage

### 1.1 建立儲存體帳號

```bash
# 變數（請依實際環境替換）
RG="<resource-group>"
SA="<storage-account>"
LOCATION="southcentralus"

az group create --name "$RG" --location "$LOCATION"

az storage account create \
  --name "$SA" \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --sku Standard_LRS \
  --kind StorageV2 \
  --allow-blob-public-access true
```

> `--allow-blob-public-access true` 是必要的：前端需要匿名讀取 blob。若建立時未開啟，之後必須在儲存體設定中補開，否則容器無法設為公開。

### 1.2 建立容器並設為公開讀取

```bash
az storage container create \
  --account-name "$SA" \
  --name flight-data \
  --public-access blob \
  --auth-mode login
```

確認公開層級：

```bash
az storage container show \
  --account-name "$SA" \
  --name flight-data \
  --query "properties.publicAccess" \
  --auth-mode login
```

預期輸出：`"blob"`

> 若出現 `You do not have the required permissions needed to perform this operation`，代表目前登入的帳號缺少 `Storage Blob Data Contributor`（或 `Storage Blob Data Reader`）角色。請由訂閱管理員指派角色，或改用 `--auth-mode key` 搭配帳戶金鑰。

### 1.3 產生 Container SAS

前端只需讀取，Worker 需要建立與寫入，因此權限為 `r`（讀）、`c`（建立）、`w`（寫入）：

```bash
az storage container generate-sas \
  --account-name "$SA" \
  --name flight-data \
  --permissions rcw \
  --expiry 2026-12-31T23:59:59Z \
  --https-only \
  --auth-mode login \
  -o tsv
```

組合完整的 Container SAS URL（Worker 與 GitHub Actions 都使用這個值）：

```text
https://<storage-account>.blob.core.windows.net/flight-data?<sas>
```

**請務必記錄到期日並設定提醒。** SAS 過期後，Worker 的每次上傳都會收到 `403`，航班資料即停止更新。

> 安全提醒：SAS URL 等同憑證，**不可**寫入 `wrangler.toml`、`.dev.vars` 以外的版本控制檔案，也不可貼進 issue 或文件。

### 1.4 建立資料檔（可選）

前端與 Worker 都會指向 `data-penghu.jsonp`。首次部署時該檔案尚未存在是正常的，Worker 第一次執行就會建立。若要在上線前先確認前端可讀，可手動上傳一份範例（格式見 [data.json](airports/penghu/data.json)）：

```bash
az storage blob upload \
  --account-name "$SA" \
  --container-name flight-data \
  --name data-penghu.jsonp \
  --file docs/airports/penghu/data.json \
  --auth-mode login
```

> 注意：`data.json` 是純 JSON，正式檔是 **JSONP**（外層包 `__penghuFlightDataCallback(...)`）。手動上傳僅供連通性測試，Worker 執行後會被正確格式覆寫。

> 若 `--auth-mode login` 出現權限錯誤，代表登入帳號缺少資料平面角色（`Storage Blob Data Contributor`）。可改用 `--auth-mode key` 搭配儲存體帳戶金鑰，或請管理員指派角色。

---

## 步驟二：前端 GitHub Pages

### 2.1 本機建置

```bash
npm ci
npm run pages:build
```

- 來源目錄：`public/`
- 輸出目錄：`public/dist`（腳本會先清空再重建）
- HTML 會壓縮（移除註解、空白、多餘屬性），其餘檔案原樣複製

本機預覽：

```bash
npm start     # 先 build，再啟動開發伺服器並監看變更
```

### 2.2 啟用 GitHub Pages

1. 進入 repo → **Settings** → **Pages**
2. **Build and deployment** → **Source** 選擇 **GitHub Actions**
3. 推送變更至 `main`，`deploy.yml` 會自動執行

**部署觸發條件**（見 `.github/workflows/deploy.yml`）：

- 分支：`main`
- 路徑：`public/**`、`scripts/minify-public.cjs`、`package.json`、`package-lock.json`、`.github/workflows/deploy.yml`
- 亦支援手動觸發（`workflow_dispatch`）

> 只改 `docs/` 或 `workers/` 不會觸發前端部署，這是預期行為。

### 2.3 設定自訂網域

1. **Settings** → **Pages** → **Custom domain** 輸入網域，例如 `taiwan-airport-flights.gh.miniasp.com`
2. 在 DNS 供應商建立 CNAME 記錄：

   | 類型 | 名稱 | 值 | Proxy |
   |---|---|---|---|
   | CNAME | `taiwan-airport-flights.gh`（zone 為 `miniasp.com` 時） | `<owner>.github.io` | **關閉（DNS only）** |

   > 記錄名稱取決於 DNS zone。若 zone 是 `miniasp.com`，名稱為 `taiwan-airport-flights.gh`；若 zone 是 `gh.miniasp.com`，名稱則為 `taiwan-airport-flights`。兩者最終都要解析為 `taiwan-airport-flights.gh.miniasp.com`。

3. 等待 DNS 生效後勾選 **Enforce HTTPS**

**本專案現況：** CNAME 指向 `doggy8088.github.io`，且為 **DNS only**（未經 Cloudflare 代理）。這代表 Cloudflare 不會產生任何網站分析數據；若日後需要流量統計，必須改為代理模式或另外加裝分析工具。

> **注意：** 自訂網域是在 GitHub repo 設定中管理，**不是**靠 `public/CNAME` 檔案（本專案沒有 CNAME 檔案）。若同時存在 `CNAME` 檔案與設定值，可能互相覆蓋。

---

## 步驟三：Cloudflare Worker

完整說明見 [cloudflare-workers-setup.md](cloudflare-workers-setup.md)，此處僅列最小必要步驟。

### 3.1 登入

```bash
cd workers/flight-poller
npx wrangler login
```

無頭環境改用 API Token（需 `Workers Scripts:Edit`、`Account Settings:Read`）：

```bash
export CLOUDFLARE_API_TOKEN="<your-api-token>"
```

### 3.2 確認設定

`workers/flight-poller/wrangler.toml`：

```toml
name = "taiwan-airport-flights"
main = "src/index.js"
compatibility_date = "2024-09-23"

[triggers]
crons = ["* * * * *"]
```

- `crons` 為每分鐘觸發。Worker 內部仍會檢查台北時間，僅在 **07:00–22:59** 執行抓取與上傳。
- **目前 repo 的設定為 `crons = []`（排程已暫停）**。要開始輪詢請改回 `crons = ["* * * * *"]` 並重新部署，或使用 [啟動或停止 Worker 排程](#暫停或恢復-cron-trigger) workflow 選擇 `start`。

### 3.3 部署

```bash
npx wrangler deploy
```

### 3.4 設定 Secret

**順序很重要**：先 `deploy` 建立 Worker，再設定 Secret。

```bash
npx wrangler secret put AZURE_CONTAINER_SAS_URL
```

貼上步驟 1.3 產生的 Container SAS URL。確認：

```bash
npx wrangler secret list
```

### 3.5 自動部署（建議）

`.github/workflows/deploy-worker.yml` 會在 `workers/flight-poller/**` 有變更並推送至 `main` 時：

1. 執行單元測試（`npm test`，Vitest）
2. 以 `cloudflare/wrangler-action@v3` 部署
3. 建立 GitHub Release，內含 workers.dev 網址與 Cloudflare Dashboard 連結

需要的 Secrets 見下一節。

> 手動於本機部署與 CI 自動部署會互相覆蓋。若採 CI 自動部署，請避免同時手動 `wrangler deploy`。

---

## 步驟四：GitHub Secrets 總表

設定路徑：repo → **Settings** → **Secrets and variables** → **Actions** → **New repository secret**

| Secret 名稱 | 用途 | 來源 | 使用位置 |
|---|---|---|---|
| `AZURE_CONTAINER_SAS_URL` | Worker 與輪詢腳本寫入 Blob 的授權 | 步驟 1.3 產生的 Container SAS URL | `deploy-worker.yml`、`flight-cache-to-azure.yml` |
| `CF_ACCOUNT_ID` | Cloudflare 帳號 ID | Cloudflare Dashboard 右側欄 | `deploy-worker.yml` |
| `CF_ACCOUNT_KEY` | Cloudflare API Token | Dashboard → My Profile → API Tokens | `deploy-worker.yml` |

**Cloudflare API Token 權限：**

- `Workers Scripts:Edit`
- `Account Settings:Read`（用於讀取 workers.dev 子網域以產生部署網址）

> Worker 執行時使用的 `AZURE_CONTAINER_SAS_URL` 是設定在 **Cloudflare**（`wrangler secret put`），與 GitHub Secret 是兩份獨立的值。**SAS 更新時兩邊都要改**，否則會出現「網站有資料但停在舊時間」或「CI 部署成功但 Worker 上傳失敗」的混合狀態。

---

## 驗證清單

依序執行，全部通過才算完成安裝。

### 1. 網站可存取

```bash
curl -sI https://<your-domain>/ | head -5
```

預期：`HTTP/2 200`、`server: GitHub.com`

### 2. 前端可取得資料

```bash
curl -sI https://<storage-account>.blob.core.windows.net/flight-data/data-penghu.jsonp \
  | grep -iE '^(HTTP|last-modified|content-type)'
```

預期：`200`、`Content-Type: application/javascript`、`Last-Modified` 在數分鐘內。

### 3. 資料持續更新

等待 2–3 分鐘後再次執行上一步，`Last-Modified` 應該往前推進。

若時間停在某個固定值，先確認是否已過服務時段（台北時間 23:00–06:59 不更新）。

### 4. Worker 日誌正常

```bash
cd workers/flight-poller
npx wrangler tail
```

預期每分鐘出現一次，且包含：

```text
INFO Starting fetch and upload. {...}
INFO Uploaded blob successfully. {"rows":57,"azureStatus":201,...}
```

### 5. Pages 憑證

```bash
gh api repos/<owner>/<repo>/pages --jq '{cname:.cname,cert:.https_certificate.state}'
```

預期：`cert` 為 `approved`。

### 6. Worker 單元測試

```bash
cd workers/flight-poller
npm ci
npm test
```

---

## 日常維運

### 更新 SAS URL（到期前）

```bash
# 1. 更新 Cloudflare Worker
cd workers/flight-poller
npx wrangler secret put AZURE_CONTAINER_SAS_URL

# 2. 更新 GitHub Secret（供 CI 部署與備援輪詢使用）
gh secret set AZURE_CONTAINER_SAS_URL --repo <owner>/<repo>
```

### 查看即時日誌

```bash
cd workers/flight-poller
npx wrangler tail
```

### 重新部署前端

```bash
npm ci
npm run pages:build
# 推送 public/ 變更至 main，或手動觸發 workflow
gh workflow run deploy.yml --repo <owner>/<repo>
```

### 重新部署 Worker

```bash
cd workers/flight-poller
npx wrangler deploy
```

### 暫停或恢復 Cron Trigger

**方式一（GitHub Actions，建議）**：到 **Actions** → **啟動或停止 Worker 排程** → **Run workflow**，選擇 `stop` 或 `start`。

此 workflow 會直接呼叫 Cloudflare API 修改排程，並把結果同步回 `workers/flight-poller/wrangler.toml`，確保 repo 設定與雲端實際狀態一致。執行完成後可在該次執行的 **Summary** 看到變更前後的排程。

**方式二（Dashboard）**：Workers & Pages → `taiwan-airport-flights` → **Triggers** → 刪除 Cron。

**方式三（設定檔，實測無效）**：`wrangler.toml` 的 `crons` 改為空陣列後部署，**不會**移除已存在的 Cron Trigger。

```toml
[triggers]
crons = []
```

```bash
npx wrangler deploy   # 實測：部署成功，但舊的 * * * * * 仍存在
```

> 2026-12-03 實測：以 `crons = []` 部署後，Cloudflare 上的排程仍為 `* * * * *`（`created_on` 未變），必須透過方式一或方式二的 API／Dashboard 才會真正移除。因此**不建議**用設定檔作為暫停手段。

> 方式一與方式二都只停止排程，**不會刪除 Worker**。恢復時請使用方式一選擇 `start`（此路徑已驗證可正確重新加入排程）。
>
> 「把 `crons` 改回 `["* * * * *"]` 再部署」是否同樣能恢復排程，**尚未實測**，建議優先使用方式一。
>
> 暫停後航班資料會停止更新，網站仍可存取但顯示最後一次的資料。

### 檢查部署歷史

```bash
gh run list --repo <owner>/<repo> --limit 10
gh release list --repo <owner>/<repo>
```

---

## 疑難排解

### 網站顯示舊資料

依序判斷：

1. 現在是否在服務時段內？（台北時間 07:00–22:59）
2. Blob 的 `Last-Modified` 是否在數分鐘內？若否，代表 Worker 沒在寫入。
3. `wrangler tail` 是否有錯誤？最常見是 SAS 過期造成 `403`。
4. 若 Blob 持續更新但網頁仍是舊資料 → 瀏覽器快取或 JSONP 逾時（前端逾時為 8 秒），請強制重新整理。

### 上傳失敗：`Azure PUT failed: 403`

**原因：** SAS 過期或權限不足（需 `r`、`c`、`w`）。

**處理：**

1. 重新產生 Container SAS（步驟 1.3）
2. `npx wrangler secret put AZURE_CONTAINER_SAS_URL`
3. 同步更新 GitHub Secret
4. 以 `wrangler tail` 確認 `sasPermissions` 與 `sasExpiresAt`

### 航班資料解析結果為空（0 rows）

**原因：** 澎湖機場網站 HTML 結構變更。

**處理：**

1. 開啟 [澎湖機場航班頁](https://www.mkport.gov.tw/Flight/moreArrival.aspx?1=1&MenuID=5F8C5942FDC5D1C4) 確認頁面正常
2. 若結構改變，更新 `workers/flight-poller/src/index.js` 的解析邏輯，並同步檢查 `scripts/poll-flight-to-azure.mjs`
3. 修改後執行 `npm test`，推送至 `main` 由 CI 部署

### Pages 沒有自動部署

- 確認推送的是 `main` 分支
- 確認變更路徑符合 `deploy.yml` 的 `paths` 篩選
- 至 **Actions** 頁面查看 `Deploy to GitHub Pages` 的失敗原因
- 確認 Pages 的 Source 為 **GitHub Actions**（不是 `Deploy from a branch`）

### 自訂網域顯示 404 或憑證錯誤

- DNS CNAME 是否指向 `<owner>.github.io`
- CNAME 的 Proxy 是否誤開（本專案為 DNS only）
- 等待 DNS 傳播後再按 **Check again**，憑證簽發通常需數分鐘至數小時

### Cron 沒有準時執行

Cloudflare Cron Trigger 有 ±30 秒誤差，屬正常現象。若完全沒執行，檢查 **Triggers** 分頁是否仍有 `* * * * *`。

### 無法列出容器內的檔案

`az storage blob list` 需要 `Storage Blob Data Reader` 角色。缺少角色時可改用 `--auth-mode key`，或請管理員指派角色。

---

## 附錄 A：雲端資源清單

以下為本專案正式環境實際使用的資源（2026-12 查證）。

### GitHub

| 資源 | 識別 | 用途 | 可否刪除 | 刪除後影響 |
|---|---|---|---|---|
| GitHub Pages 站台 | `https://taiwan-airport-flights.gh.miniasp.com/` | 前端靜態網站 | 否（核心） | 網站無法存取 |
| 自訂網域 | `taiwan-airport-flights.gh.miniasp.com`（CNAME → `doggy8088.github.io`，DNS only） | 對外網址 | 可，但需同步改文件 | 只能用 `*.github.io` 網址 |
| Secret `AZURE_CONTAINER_SAS_URL` | repo Secrets | CI 輪詢與部署授權 | 否 | 備援輪詢與部署失敗 |
| Secret `CF_ACCOUNT_ID` | repo Secrets | Worker 部署 | 否（若保留 Worker） | 無法自動部署 Worker |
| Secret `CF_ACCOUNT_KEY` | repo Secrets | Worker 部署 | 否（若保留 Worker） | 無法自動部署 Worker |
| Workflow `Deploy to GitHub Pages` | id `224215354` | 前端自動部署 | 否 | 前端需手動部署 |
| Workflow `部署 Worker 至 Cloudflare` | id `253468033` | Worker 自動部署 + 建 Release | 視需求 | 推送 Worker 變更不會自動上線 |
| Workflow `啟動或停止 Worker 排程` | `toggle-worker-schedule.yml` | 手動啟動／停止 Cron 排程 | 視需求 | 需改用 Dashboard 或設定檔切換 |
| Workflow `Flight cache -> Azure Blob` | id `224215355`（**已停用**） | 舊版長時段輪詢備援 | 可 | 失去備援輪詢能力 |
| Release / Tag | `worker-20260425172609`、`worker-20260330181731` | Worker 部署記錄 | 可 | 失去部署歷程 |

### Azure

| 資源 | 識別 | 用途 | 可否刪除 | 刪除後影響 |
|---|---|---|---|---|
| 訂閱 | `MINIASP-Wayne`（`be4d1610-…`） | 資源所屬訂閱 | 否 | — |
| 資源群組 | `duotify-learn-old`（`southcentralus`） | 僅含本儲存體帳號 | 否 | 連帶刪除儲存體 |
| 儲存體帳號 | `duotifylearnfiles`（StorageV2） | 航班資料儲存 | **不可整帳號刪除** | 與其他 11 個容器共用，會影響 `idioms`、`stroke`、`app-state`、`uploads` 等服務 |
| 容器 | `flight-data`（公開層級 `blob`） | 航班資料與輪詢日誌 | 可，但需先停 Worker | 前端無法取得資料 |
| Blob | `data-penghu.jsonp` | 前端讀取的 JSONP 資料 | 可 | 前端顯示無資料 |
| Blob 前綴 | `logs/YYYY-MM-DD/run-*.log` | 備援輪詢的錯誤日誌 | 可 | 失去歷史錯誤記錄 |

### Cloudflare

| 資源 | 識別 | 用途 | 可否刪除 | 刪除後影響 |
|---|---|---|---|---|
| Worker | `taiwan-airport-flights` | 每分鐘抓取並上傳航班資料 | 可（目前**保留運行中**） | 資料停止更新，網站顯示舊資料 |
| Cron Trigger | `* * * * *`（台北 07:00–22:59 生效） | 觸發 Worker | 可 | 同上 |
| DNS Zone | `miniasp.com` | 僅含指向 GitHub Pages 的 CNAME（未代理） | 否 | 自訂網域失效 |

> **下架順序建議**：停用 workflow `253468033` → 刪除 Worker（`wrangler delete`）→ 視需求保留或刪除 `flight-data` 容器。**請勿刪除整個儲存體帳號**，它為多個服務共用。

---

## 附錄 B：已知限制

1. **沒有流量統計**：前端未安裝任何分析工具（GA、Cloudflare Web Analytics 等），GitHub Pages 也不提供訪客數據，且自訂網域為 DNS only，因此**無法得知實際訪客數**。若需要，必須另外加裝。
2. **服務時段限制**：Worker 僅在台北時間 07:00–22:59 更新資料，其餘時段網站顯示最後一次成功抓取的內容。
3. **SAS 需人工續約**：SAS 到期後資料會停止更新，目前沒有自動輪替機制。請記錄到期日並設定提醒。
4. **單一資料來源**：航班資料僅來自澎湖機場公開網頁，若該站改版或封鎖，解析會失敗（表現為 0 rows 或 HTTP 錯誤）。
5. **備援輪詢已停用**：`flight-cache-to-azure.yml` 目前為 `disabled_manually`。若 Worker 發生問題，可手動啟用作為應急方案：

   ```bash
   gh workflow enable "Flight cache -> Azure Blob" --repo <owner>/<repo>
   ```

   啟用後每個時段最多執行 6 小時，時段切換會有 1 分鐘間隔損失。
