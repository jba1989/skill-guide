# Cloudflare 平台全覽

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:cloudflare`

## 描述功能

此 skill 是 Cloudflare 平台的綜合導覽技能，涵蓋所有主要產品線。提供決策樹協助你快速找到正確的產品，再載入對應的詳細參考資料。主要涵蓋：

- **運算（Compute）**：Workers、Pages、Durable Objects、Workflows、Containers
- **儲存（Storage）**：KV、D1、R2、Queues、Hyperdrive、Vectorize
- **AI / 機器學習**：Workers AI、Vectorize、Agents SDK、AI Gateway
- **網路與連線**：Tunnel、Spectrum、Argo Smart Routing
- **資安**：WAF、DDoS 防護、Bot Management、API Shield、Turnstile
- **媒體與內容**：Images、Stream、Browser Rendering
- **分析與觀測**：Analytics Engine、Web Analytics、GraphQL API
- **基礎設施即程式碼**：Terraform、Pulumi

## 設計理念

- **優先從文件檢索**：Cloudflare 平台持續更新，API 限制、定價、設定選項以官方文件為準，不依賴預訓練知識
- **決策樹導航**：透過結構化問題快速鎖定正確產品，避免選錯工具
- **整合平台思維**：各產品之間可透過 bindings 無縫整合，在 Worker 中直接使用 KV、D1、R2、AI 等服務

## 使用情境

- 不確定要用哪個 Cloudflare 產品時，用此 skill 進行決策
- 需要了解 Cloudflare 全平台產品地圖
- 從運算、儲存、AI、網路、資安等不同角度規劃架構
- 需要整合多個 Cloudflare 產品的複雜專案

## 使用範例

### 需要執行程式碼時

| 需求 | 選用產品 |
|------|---------|
| 無狀態邊緣函式 | Workers |
| 全端 Web App，Git 自動部署 | Pages |
| 有狀態協調、即時功能 | Durable Objects |
| 長時間多步驟工作 | Workflows |
| 執行容器 | Containers |
| 排程任務（Cron） | Cron Triggers |

### 需要儲存資料時

| 需求 | 選用產品 |
|------|---------|
| 鍵值對（設定、Session、快取） | KV |
| 關聯式 SQL | D1（SQLite）或 Hyperdrive（現有 Postgres/MySQL）|
| 物件/檔案儲存（S3 相容） | R2 |
| 訊息佇列（非同步處理） | Queues |
| 向量嵌入（AI/語義搜尋） | Vectorize |
| 每個實體的強一致性狀態 | Durable Objects |

### 需要 AI / ML 時

| 需求 | 選用產品 |
|------|---------|
| 執行推論（LLM、嵌入、圖像） | Workers AI |
| 向量資料庫 RAG/搜尋 | Vectorize |
| 有狀態 AI Agent | Agents SDK |
| 多 AI 提供者的閘道（快取、路由） | AI Gateway |

### 需要資安時

| 需求 | 選用產品 |
|------|---------|
| Web 應用防火牆 | WAF |
| DDoS 防護 | DDoS Protection |
| Bot 偵測與管理 | Bot Management |
| API 保護 | API Shield |
| CAPTCHA 替代方案 | Turnstile |

## 相關技術

- **Workers**：Cloudflare 邊緣運算核心，V8 隔離環境
- **Pages**：前端部署平台，支援 Git 整合
- **Durable Objects**：有狀態邊緣計算
- **KV / D1 / R2**：不同類型的雲端儲存
- **Workers AI**：整合超過 50 個開源模型的邊緣推論平台
- **Vectorize**：Cloudflare 原生向量資料庫
- **Agents SDK**：建構有狀態 AI Agent 的框架
- **Wrangler**：Cloudflare 開發者 CLI 工具
- **Terraform / Pulumi**：基礎設施即程式碼工具
