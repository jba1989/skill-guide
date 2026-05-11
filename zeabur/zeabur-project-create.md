# Zeabur 建立專案

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-project-create`

## 描述功能

在 Zeabur 平台上建立新專案，並部署 Template 至新專案。建立專案時必須指定部署的伺服器，Region 格式為 `server-<server-id>`，不可使用舊版或猜測的 Region 代碼。

## 設計理念

建立專案必須先確認用戶擁有的伺服器，再讓用戶選擇要使用的伺服器（不可代為選擇），最後以 `server-<server-id>` 格式作為 Region。若用戶沒有伺服器，需引導先租用伺服器。不可硬編碼或猜測 Region 代碼（舊版如 `hnd1`、`tpe1` 已棄用）。

## 使用情境

- 用戶說「建立專案」、「新專案」或「設定新環境」
- 在部署 Template 前需要先建立專案
- 用戶沒有合適的現有專案可使用

## 使用範例

**完整建立專案流程**

```bash
# 步驟 1：列出用戶的所有伺服器
npx zeabur@latest server list -i=false --json

# 步驟 2：向用戶展示伺服器清單，詢問要使用哪台
# （包含伺服器名稱、供應商、地區，讓用戶自行選擇）

# 步驟 3：建立專案（Region 格式為 server-<server-id>）
npx zeabur@latest project create \
  -n "my-project" \
  -r "server-<server-id>" \
  -i=false --json

# 步驟 4：取得專案 ID
PROJECT_ID=$(npx zeabur@latest project list -i=false --json \
  | jq -r '.[] | select(.name == "my-project") | ._id')
echo "Project ID: $PROJECT_ID"
echo "Dashboard: https://zeabur.com/projects/$PROJECT_ID"
```

**部署 Template 至新專案**

```bash
npx zeabur@latest template deploy -i=false --json \
  -f template.yml \
  --project-id $PROJECT_ID \
  --var PUBLIC_DOMAIN=myapp \
  --var KEY=value
```

**重要注意事項**

- Region 格式必須為 `server-<server-id>`，不可硬編碼如 `hnd1`、`tpe1` 等舊版代碼
- 不可代替用戶選擇伺服器，必須讓用戶自行決定
- 若用戶沒有伺服器，先使用 `zeabur-server-rent` 技能引導租用
- 部分 Template 需要專用伺服器（若出現 `REQUIRE_DEDICATED_SERVER` 錯誤，需先租用專用伺服器）
