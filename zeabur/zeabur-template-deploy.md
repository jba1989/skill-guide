# Zeabur Template 部署

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-template-deploy`

## 描述功能

透過 CLI 部署 Zeabur Template 或常用服務（資料庫、自架應用程式）至指定專案。支援 MongoDB、PostgreSQL、MySQL、Redis、MinIO 等資料庫，以及 WordPress、Ghost、n8n、Logto、Umami 等各類開源服務的一鍵部署。

## 設計理念

CLI 自動化環境中必須使用 `-i=false` 非互動模式，並搭配 `--project-id` 和 `--var` 旗標提供所有必要參數。Template 所需的變數定義在 YAML 的 `spec.variables` 區段，若有缺漏 CLI 會顯示明確的錯誤提示。

## 使用情境

- 用戶說「部署 Template」、「安裝 Template」或要求部署已知服務
- 部署 MongoDB、PostgreSQL、MySQL、Redis 等資料庫
- 部署 WordPress、Ghost、n8n、Logto 等自架應用程式
- 部署本地 Template YAML 檔案至指定專案

## 使用範例

**基本非互動模式部署**

```bash
npx zeabur@latest template deploy -i=false \
  -f template.yaml \
  --project-id <project-id> \
  --var KEY1=value1 \
  --var KEY2=value2
```

**部署含網域設定的 Template**

```bash
npx zeabur@latest template deploy -i=false \
  -f https://example.com/template.yaml \
  --project-id abc123 \
  --var PUBLIC_DOMAIN=myapp \
  --var ADMIN_EMAIL=admin@example.com
```

**部署本地 Template 檔案**

```bash
npx zeabur@latest template deploy -i=false \
  -f zeabur-template-myapp.yaml \
  --project-id abc123 \
  --var PUBLIC_DOMAIN=myapp
```

**旗標說明**

| 旗標 | 說明 |
|------|------|
| `-f, --file` | Template 檔案路徑或 URL |
| `--project-id` | 目標專案 ID |
| `--var` | Template 變數（可重複使用） |
| `--skip-validation` | 跳過 Template 驗證 |
| `-i=false` | 非互動模式（自動化必用） |

**查找 Template 所需變數**

Template 變數定義在 YAML 的 `spec.variables` 區段：

```yaml
spec:
  variables:
    - key: PUBLIC_DOMAIN
      type: DOMAIN
      name: Domain
      description: Enter your domain prefix
    - key: DB_NAME
      type: STRING
      name: Database Name
      description: Database name
```

**常見問題排解**

| 問題 | 解決方式 |
|------|----------|
| 互動式提示卡住 | 一定要使用 `-i=false` 搭配 `--project-id` 和 `--var` |
| 缺少變數錯誤 | 補充所有必要的 `--var` 旗標 |
| 含 `${REF}` 的變數 | 使用字面值，或部署後在 Dashboard 設定 |
| DOMAIN 類型驗證失敗 | 系統自動檢查網域可用性，需換個前綴 |
