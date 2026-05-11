# 建立新的 Claude Agent SDK 應用程式

> **Plugin：** agent-sdk-dev
> **類型：** Command
> **呼叫方式：** `/agent-sdk-dev:new-sdk-app [project-name]`

## 描述功能

互動式引導使用者建立一個完整的 Claude Agent SDK 應用程式，支援 TypeScript 與 Python 兩種語言。指令會逐步詢問需求（語言、專案名稱、Agent 類型、起點範本、工具選擇），然後自動完成專案初始化、SDK 安裝、環境設定，並在最後啟動對應的驗證 Agent 確保專案設定正確。

## 設計理念

建立一個新的 Agent SDK 應用程式涉及許多容易出錯的步驟：確認最新的套件版本、設定正確的 TypeScript 模組配置、建立環境變數範本等。此指令將這些步驟自動化，並在完成後執行驗證，確保產出的專案是可以立即運行的。強調一次詢問一個問題，避免讓使用者同時面對多個選擇。

## 使用情境

- 想要快速搭建一個新的 Claude Agent SDK 專案骨架
- 不確定如何正確配置 TypeScript 的 ES 模組設定來使用 SDK
- 想要一個包含正確錯誤處理與環境變數配置的起點範本
- 建立各類型 Agent（程式碼代理、客服機器人、自訂業務代理等）

## 使用範例

**基本使用：**
```
/agent-sdk-dev:new-sdk-app
```

**指定專案名稱：**
```
/agent-sdk-dev:new-sdk-app my-coding-agent
```

**互動式問答流程：**
1. 「您想使用 TypeScript 還是 Python？」
2. 「您想為專案取什麼名稱？」（若已提供則跳過）
3. 「您要建立哪種 Agent？（程式碼代理、商業代理、自訂代理）」
4. 「您想要的起點：Hello World 範例、包含常用功能的基礎 Agent，還是基於您的使用情境的特定範例？」
5. 「確認工具選擇（npm/yarn/pnpm 或 pip/poetry）」

## 建立流程

1. **閱讀官方文件**（WebFetch 取得最新 SDK 資訊）
2. **確認最新套件版本**（npm 或 PyPI）
3. **專案初始化**：建立目錄、初始化套件管理器
4. **安裝 SDK**：`@anthropic-ai/claude-agent-sdk` 或 `claude-agent-sdk`
5. **建立起始檔案**：含適當範例、錯誤處理與詳細註解
6. **設定環境**：建立 `.env.example`、將 `.env` 加入 `.gitignore`
7. **型別驗證**（TypeScript）：執行 `npx tsc --noEmit` 直到零錯誤
8. **啟動驗證 Agent**：TypeScript 使用 `agent-sdk-verifier-ts`，Python 使用 `agent-sdk-verifier-py`
9. **提供後續指引**：API 金鑰設定、執行方式、實用資源連結

## 重要注意事項

- 指令始終安裝最新版本的 SDK，確保使用最新的功能與安全修正
- TypeScript 專案必須通過 `tsc --noEmit` 型別檢查才算完成
- Python 專案會驗證 import 與基本語法
- 所有產出的程式碼都包含詳細的說明性註解
