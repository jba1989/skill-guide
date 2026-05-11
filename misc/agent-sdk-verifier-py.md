# Python Agent SDK 驗證 Agent

> **Plugin：** agent-sdk-dev
> **類型：** Agent
> **呼叫方式：** 由 `/agent-sdk-dev:new-sdk-app` 自動呼叫，或透過 Task 工具手動啟動

## 描述功能

徹底驗證 Python Agent SDK 應用程式是否正確設定、遵循官方 SDK 最佳實踐，並準備好部署或測試。使用 Sonnet 模型，確認 SDK 安裝、Python 環境設定、程式碼模式與安全性，並對照官方文件（透過 WebFetch 取得最新版本）進行比對，產出包含整體狀態的詳細驗證報告。

## 設計理念

Python Agent SDK 應用程式的常見問題包括：virtual environment 設定不完整、import 路徑錯誤，以及依賴項目未正確記錄在 `requirements.txt` 或 `pyproject.toml` 中。此 Agent 以確保環境可重現性與安全性為核心，對照 Anthropic 官方 Python SDK 文件驗證每個設定細節。

## 使用情境

- 建立新的 Python Agent SDK 專案後，進行完整性驗收
- 修改了 SDK 相關程式碼後，確認沒有引入問題
- 遷移到新版本 SDK 後，驗證相容性
- 準備部署或分享專案前，確認設定完整且安全

## 使用範例

由 `new-sdk-app` 指令自動觸發，或直接描述：
```
請使用 agent-sdk-verifier-py 驗證這個 Python Agent SDK 專案
```

## 驗證項目

**SDK 安裝與設定**
- `claude-agent-sdk` 是否已安裝（檢查 `requirements.txt`、`pyproject.toml` 或 pip list）
- SDK 版本是否合理（非過舊版本）
- Python 版本是否符合要求（通常需要 Python 3.8+）

**Python 環境設定**
- `requirements.txt` 或 `pyproject.toml` 是否存在
- 依賴項目是否正確記錄
- 環境是否可重現

**SDK 使用模式**
- 是否正確從 `claude_agent_sdk` 匯入
- Agent 初始化是否遵循 SDK 文件
- 串流與單一模式的回應處理是否正確
- 權限設定是否符合規範
- MCP 伺服器整合（若有）是否正確

**程式碼品質**
- 基本語法是否正確
- Import 是否都可用
- 是否有適當的錯誤處理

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
- 語法錯誤或 import 問題

警告（若有）：
- 次優的 SDK 使用模式
- 缺少的文件說明或安裝指引

通過的檢查：
- 正確設定的項目

建議：
- 具體改進建議與 SDK 文件連結
```
