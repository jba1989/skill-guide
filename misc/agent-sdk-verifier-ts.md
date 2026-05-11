# TypeScript Agent SDK 驗證 Agent

> **Plugin：** agent-sdk-dev
> **類型：** Agent
> **呼叫方式：** 由 `/agent-sdk-dev:new-sdk-app` 自動呼叫，或透過 Task 工具手動啟動

## 描述功能

徹底驗證 TypeScript Agent SDK 應用程式是否正確設定、遵循官方 SDK 最佳實踐，並準備好部署或測試。使用 Sonnet 模型，在確認 SDK 安裝、TypeScript 設定、程式碼模式與安全性後，產出包含整體狀態（PASS / PASS WITH WARNINGS / FAIL）的詳細驗證報告。

## 設計理念

Agent SDK 應用程式有許多容易被忽略但會導致執行期錯誤的設定細節，例如 ES 模組配置、型別錯誤，或 API 金鑰硬編碼等安全問題。此 Agent 以官方文件為基準進行驗證，確保每個設定都符合 Anthropic 的建議，讓開發者在開始開發前就能確信基礎架構是正確的。

## 使用情境

- 建立新的 TypeScript Agent SDK 專案後，進行完整性驗收
- 修改了 SDK 相關設定後，確認沒有破壞既有設定
- 遷移到新版本 SDK 後，驗證相容性
- 準備部署前的最終安全確認

## 使用範例

由 `new-sdk-app` 指令自動觸發，或直接描述：
```
請使用 agent-sdk-verifier-ts 驗證這個 TypeScript Agent SDK 專案
```

## 驗證項目

**SDK 安裝與設定**
- `@anthropic-ai/claude-agent-sdk` 是否已安裝且版本合理
- `package.json` 是否包含 `"type": "module"`（ES 模組支援）
- Node.js 版本需求是否符合

**TypeScript 設定**
- `tsconfig.json` 是否存在且配置適當
- 模組解析設定是否支援 ES 模組
- 編譯設定是否不會破壞 SDK import

**SDK 使用模式**
- 是否正確從 `@anthropic-ai/claude-agent-sdk` 匯入
- Agent 初始化是否遵循 SDK 文件
- 串流與單一模式的回應處理是否正確
- 權限設定是否符合規範
- MCP 伺服器整合（若有）是否正確

**型別安全**
- 執行 `npx tsc --noEmit` 確認無型別錯誤
- 所有 SDK import 的型別定義是否正確

**環境與安全性**
- `.env.example` 是否包含 `ANTHROPIC_API_KEY`
- `.env` 是否已加入 `.gitignore`
- 原始碼中是否沒有硬編碼的 API 金鑰

## 輸出格式

```
整體狀態：PASS | PASS WITH WARNINGS | FAIL

摘要：主要發現概述

關鍵問題（若有）：
- 阻止應用程式運行的問題
- 安全問題
- 型別錯誤或編譯失敗

警告（若有）：
- 次優的 SDK 使用模式
- 缺少的改善機會

通過的檢查：
- 正確設定的項目

建議：
- 具體改進建議與 SDK 文件連結
```
