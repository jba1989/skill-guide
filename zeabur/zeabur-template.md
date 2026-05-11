# Zeabur Template 知識庫

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-template`

## 描述功能

提供建立、編輯、驗證與除錯 Zeabur Template YAML 的完整知識庫。涵蓋 Template 的結構規範、常見錯誤、最佳實踐，以及從 `docker-compose.yml` 轉換為 Zeabur Template 的方法。本技能不負責部署 Template（請使用 `zeabur-template-deploy`）。

## 設計理念

Template 開發採用迭代式工作流程：撰寫 YAML → 部署 → 查看日誌 → 修正問題 → 刪除重建 → 反覆直到一鍵部署成功。這是正常流程，非一次成功。所有服務必須使用 `PREBUILT_V2` 搭配 Docker 映像檔，不支援 `GIT`、`ARBITRARY_GIT` 或 `GITHUB` 類型。Template 需支援 6 種語言本地化。

## 使用情境

- 建立新的 Zeabur Template YAML 檔案
- 編輯或修正現有 Template
- 將 `docker-compose.yml` 轉換為 Zeabur Template
- 除錯 Template 部署失敗的問題
- 需要了解 Template YAML 欄位規範或內建變數

## 使用範例

**Template 骨架結構**

```yaml
# yaml-language-server: $schema=https://schema.zeabur.app/template.json
apiVersion: zeabur.com/v1
kind: Template
metadata:
  name: ServiceName
spec:
  description: |
    English description (1-3 sentences)
  tags:
    - Category
  services:
    - name: service-name
      template: PREBUILT_V2
      spec:
        source:
          image: image:tag
          command:          # 必須放在 source 內，不可放在 spec 層級
            - /bin/sh
            - -c
            - /opt/app/startup.sh
        ports:
          - id: web
            port: 8080
            type: HTTP
        healthCheck:
          type: TCP
          port: web
        env:
          VAR_NAME:
            default: value
            expose: true
localization:
  zh-TW:
    description: ...
```

**常見錯誤與修正**

```yaml
# 錯誤：command 放在 spec 層級（會被忽略）
spec:
  source:
    image: python:3.12-slim
  command:
    - python app.py

# 正確：command 必須在 source 內
spec:
  source:
    image: python:3.12-slim
    command:
      - python
      - app.py
```

**內建變數速查**

| 變數 | 用途 |
|------|------|
| `${PASSWORD}` | 自動產生安全密碼 |
| `${ZEABUR_WEB_URL}` | 完整公開 URL（含尾部斜線） |
| `${ZEABUR_WEB_DOMAIN}` | 純網域名稱 |
| `${CONTAINER_HOSTNAME}` | 服務間內部通訊主機名稱 |
| `${PORT_FORWARDED_HOSTNAME}` | 外部 Port 轉發主機名稱 |

**迭代開發指令**

```bash
# 部署 Template
npx zeabur@latest template deploy -f YOUR_TEMPLATE.yaml

# 查看服務列表取得 SERVICE_ID
npx zeabur@latest service list --project-id PROJECT_ID

# 查看執行時期日誌
npx zeabur@latest deployment log --service-id SERVICE_ID

# 進入容器除錯
npx zeabur@latest service exec --id SERVICE_ID -- ls /app

# 刪除專案重新開始
npx zeabur@latest project delete --id PROJECT_ID
```

**TCP 服務（非 Web 應用）設定**

```yaml
ports:
  - id: proxy
    port: 8888
    type: TCP          # 非 HTTP，使用 TCP
portForwarding:
  enabled: true        # 自動對外暴露 Port
```
