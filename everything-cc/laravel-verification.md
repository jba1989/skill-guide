# Laravel Verification（Laravel 驗證流程）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:laravel-verification`

## 描述功能

提供 Laravel 專案在提交 PR、重大變更後或部署前執行的完整驗證流程，包含環境檢查、Linting、靜態分析、測試覆蓋率、安全掃描及部署就緒確認，共 7 個階段。

## 設計理念

- **循序執行各階段**：每個階段建立在前一個階段的基礎上，任何階段失敗立即停止。
- **環境和 Composer 優先**：若環境或依賴有問題，後續所有步驟都無意義。
- **測試前先 Lint**：確保程式碼格式和靜態分析通過後，才執行完整測試套件。
- **安全和遷移在測試後**：確認行為正確後，再審查資料和發布步驟。

## 使用情境

- 在 Laravel 專案開啟 Pull Request 之前
- 重大重構或依賴升級後
- 部署到 Staging 或 Production 前
- 執行完整的 Lint → 測試 → 安全 → 部署就緒 Pipeline

## 使用範例

### 完整驗證流程

```bash
# 第一階段：環境檢查
php -v
composer --version
php artisan --version

# 第一點五階段：Composer 和 Autoload
composer validate
composer dump-autoload -o

# 第二階段：Linting 和靜態分析
vendor/bin/pint --test          # 程式碼格式檢查
vendor/bin/phpstan analyse      # 靜態分析（或 vendor/bin/psalm）

# 第三階段：測試和覆蓋率
php artisan test
# CI 環境加覆蓋率：
XDEBUG_MODE=coverage php artisan test --coverage

# 第四階段：安全和依賴檢查
composer audit

# 第五階段：資料庫和遷移
php artisan migrate --pretend   # 預覽遷移（不實際執行）
php artisan migrate:status      # 查看遷移狀態

# 第六階段：建置和部署就緒
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 第七階段：佇列和排程確認
php artisan schedule:list
php artisan queue:failed
# 若使用 Horizon：
php artisan horizon:status
```

### CI Pipeline 範例

```bash
composer validate
composer dump-autoload -o
vendor/bin/pint --test
vendor/bin/phpstan analyse
XDEBUG_MODE=coverage php artisan test --coverage
composer audit
php artisan migrate --pretend
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
php artisan schedule:list
```

### 各階段停止條件

| 階段 | 失敗時行動 |
|------|---------|
| 環境檢查 | 立即停止，修復後重新開始 |
| Composer | 立即停止，不繼續後續步驟 |
| Linting/靜態分析 | 停止，在執行測試前修復所有問題 |
| 測試 | 停止，所有測試必須通過才能繼續 |
| 安全掃描 | 評估 CVE 嚴重性，高危立即停止 |
| 遷移審查 | 破壞性遷移需人工審查後才能繼續 |
| 部署就緒 | 快取暖機失敗則阻擋發布 |

### 遷移審查重點

- 確認命名符合 `Y_m_d_His_*` 格式（如 `2025_03_14_154210_create_orders_table.php`）
- 審查破壞性遷移（刪除欄位、修改型別）
- 確認 `down()` 方法可回滾
- 避免不可逆的資料損失（沒有備份的情況下）

### 佇列健康檢查（僅 Staging 環境）

```bash
# 派發無副作用測試任務
php artisan tinker --execute="dispatch((new App\\Jobs\\QueueHealthcheck())->onQueue('healthcheck'))"
php artisan queue:work --once --queue=healthcheck

# 驗證任務產生預期的副作用（日誌條目、資料庫記錄等）
```
