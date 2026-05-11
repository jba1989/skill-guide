# TradingLabNet 多專案操作指南

> **Plugin 來源：** 自訂技能（本地安裝）
> **呼叫方式：** `/tradinglab-stack`

## 描述功能

這個 skill 提供 TradingLabNet 台股交易平台完整的多專案操作知識。平台由三個 Git 專案組成：`nuxt-stock`（Nuxt 4 前端）、`laravel-stock`（Laravel 11 後端 API）、`laravel-vue-nginx`（Docker Compose 基礎設施），三者透過 Docker 容器互相協作。此 skill 涵蓋容器架構說明、進容器操作的正確方式、常用 Artisan 指令、Docker 管理指令，以及各類常見問題的診斷入口。

## 設計理念

TradingLabNet 是一個多層架構的服務，問題往往橫跨多個專案層。這個 skill 的設計目標是提供一份統一的操作手冊，讓開發者在面對「前端打不到 API」、「WebSocket 通知失效」、「Queue 不處理任務」等跨層問題時，有明確的操作路徑可以依循，而不需要在三個不同的 repo 之間來回查找。特別強調**必須透過 `docker exec` 進容器執行指令**，避免在主機直接執行 `php artisan` 造成環境錯誤。

## 使用情境

- 問題同時涉及前端（Nuxt）與後端（Laravel）兩個層面時
- nginx 設定可能影響 API 或 WebSocket 行為時
- 需要重啟、查看日誌或檢查特定 Docker 容器（php-fpm、reverb、websocket worker、nginx、node）時
- 新增或除錯佇列 worker、WebSocket 廣播事件時
- 不確定要進哪個容器執行 Artisan 指令時
- 需要查看 migration 狀態或清除失敗 Queue 任務時

## 使用範例

**範例 1：排查 WebSocket 通知收不到**
```
/tradinglab-stack WebSocket 通知收不到，要怎麼除錯？
```
skill 會引導查看 `websocket-debug.md` 參考文件，並提供相關容器日誌指令。

**範例 2：執行 Artisan 指令**
```
/tradinglab-stack 幫我執行一次 migrate:status 看看
```
skill 會產出正確的 docker exec 指令：
```bash
docker exec laravel-vue-nginx-php-1 bash -c 'cd /var/www && php artisan migrate:status'
```

**範例 3：查看容器狀態**
```
/tradinglab-stack 幫我確認所有容器是否正常運作
```
skill 會執行：
```bash
docker ps --format "table {{.Names}}\t{{.Status}}"
```

## 注意事項

- **不能在主機直接執行 `php artisan`**，必須透過 `docker exec laravel-vue-nginx-php-1` 進容器操作
- 後端程式碼以 `laravel-stock` 目錄為主，`laravel-vue-nginx/php/app` 是掛載點
- `simulation-worker` 與 `scheduler-worker` 目前被註解，若需要啟動需修改 `docker-compose.yml`
- Tags 等 Laravel 操作請參考 `laravel-vue-nginx/docker-compose.yml` 與 `start.sh`
- WebSocket 相關問題請參考 `references/websocket-debug.md`
