# Zeabur 環境變數管理

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-variables`

## 描述功能

管理 Zeabur 服務的所有環境變數操作，包含新增、列出、更新、刪除及從 .env 檔案批次載入。提供正確的 CLI 語法、已知問題說明及 Shell 跳脫規則，避免常見錯誤。

## 設計理念

Zeabur 環境變數管理有三個關鍵原則：
1. 使用 `--id`（服務 ID）而非 `--name`，避免名稱查找不穩定
2. 包含 `${VAR}` 的值必須用單引號包裹，防止 Shell 提前展開為空值
3. `variable env` 指令會**完全覆蓋**現有所有變數（而非合併），使用前須謹慎

只有 `create`、`update`、`delete`、`env`、`list` 是有效的子指令；`set`、`add` 等不存在的子指令會靜默失敗，不顯示錯誤。

## 使用情境

- 所有 Zeabur 環境變數操作（新增、列出、更新、刪除）
- 用戶說「設定環境變數」、「新增變數」、「更新設定」、「刪除變數」
- 環境變數值為空或出現 `SERVICE_NOT_FOUND` 錯誤時排查
- 從 .env 檔案批次載入變數

## 使用範例

**新增環境變數**

若 key 已存在會報錯，需改用 `update`：

```bash
npx zeabur@latest variable create --id <service-id> \
  -k "KEY1=value1" \
  -k "KEY2=value2" \
  -y -i=false
```

**更新環境變數**

只更新指定的 key，不影響其他變數：

```bash
npx zeabur@latest variable update --id <service-id> \
  -k "KEY1=new_value1" \
  -y -i=false
```

**刪除環境變數**

只刪除指定的 key：

```bash
npx zeabur@latest variable delete --id <service-id> \
  --delete-keys "KEY1" \
  --delete-keys "KEY2" \
  -y -i=false
```

**列出所有環境變數**

```bash
npx zeabur@latest variable list --id <service-id> -i=false
```

**從 .env 檔案載入（警告：覆蓋所有現有變數）**

```bash
npx zeabur@latest variable env --id <service-id> -f .env
# 執行後需手動重啟服務
npx zeabur@latest service restart --id <service-id> -y -i=false
```

**處理變數引用（防止 Shell 展開）**

```bash
# 錯誤：Shell 會將 ${REDIS_URI_INTERNAL} 展開為空值
npx zeabur@latest variable create --id <service-id> \
  -k "REDIS_URL=${REDIS_URI_INTERNAL}" -y -i=false

# 正確：使用單引號防止 Shell 展開
npx zeabur@latest variable create --id <service-id> \
  -k 'REDIS_URL=${REDIS_URI_INTERNAL}' -y -i=false
```

**快速參考**

| 需求 | 指令 | 行為 |
|------|------|------|
| 新增變數 | `variable create` | 若 key 存在則報錯 |
| 修改現有變數 | `variable update` | 只更新指定的 key |
| 刪除特定變數 | `variable delete` | 只刪除指定的 key |
| 從檔案載入全部 | `variable env` | **覆蓋整個變數集** |
| 查看變數 | `variable list` | 唯讀 |
