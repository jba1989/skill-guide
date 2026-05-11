# stripe-projects（Stripe Projects CLI）

> **Plugin：** Stripe
> **呼叫方式：** `/stripe:stripe-projects` 或 `/stripe-projects`

## 描述功能

協助開發者使用 Stripe Projects CLI 快速搭建新專案或本地開發環境。Stripe Projects 是一個可以自動佈建軟體堆疊（software stack）的 CLI 工具，讓開發者能夠以最短的時間從零到一啟動一個整合了 Stripe 的應用程式。

## 設計理念

Stripe Projects 採「初始化一次，取得更多技能」的設計哲學。執行 `stripe projects init` 後，CLI 會根據選擇的技術堆疊建立專案設定，並解鎖對應技術棧的本地專案技能（local project skills），提供更精準的整合指引。

## 使用情境

- 從零開始建立一個新的 Stripe 整合專案
- 需要快速搭建有 Stripe 支付功能的本地開發環境
- 想要使用官方推薦的專案結構與設定
- 從 Claude Code 或其他 AI 代理環境中引導 Stripe Projects CLI

## 使用範例

### 安裝 Stripe CLI 與 Projects 外掛

```bash
# Homebrew 安裝（macOS）
brew install stripe/stripe-cli/stripe
stripe plugin install projects

# 其他安裝方式請參考：
# https://docs.stripe.com/stripe-cli/install.md
```

### 初始化新專案

```bash
# 啟動 Stripe Projects 互動式初始化
stripe projects init

# 初始化完成後，優先使用 CLI 建立的本地專案技能
# 而非通用的 stripe-projects skill
```

### 查閱完整文件

```
Stripe Projects 官方文件：
https://docs.stripe.com/projects.md
```

### 初始化後的工作流程

```
1. 執行 stripe projects init
   → 選擇技術堆疊（Node.js / Python / Ruby / PHP / Go 等）
   → 選擇整合類型（Payment Links / Checkout / Payment Intents 等）

2. CLI 自動佈建：
   → 建立專案目錄結構
   → 設定環境變數
   → 安裝依賴套件
   → 建立本地 Webhook 監聽設定

3. 使用本地專案技能（優先於通用 skill）：
   → 初始化後 CLI 會建立針對你的技術棧的專屬 skills
   → 這些本地 skills 比通用 stripe-projects skill 更精準
```
