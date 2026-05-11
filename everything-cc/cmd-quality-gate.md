# /quality-gate 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/quality-gate`

## 描述功能

手動觸發 ECC 品質檢查管線，對指定路徑或整個專案執行格式化檢查、Lint 檢查與型別檢查，最終產出修正清單。

## 設計理念

ECC 的品質檢查通常由 hooks 自動在工具使用後執行，但開發者有時需要手動觸發完整的品質檢查流程（例如在 CI 流程前、合併分支後、或處理遺留程式碼時）。`/quality-gate` 提供與 hooks 相同的品質管線，但由操作者主動呼叫。

**檢查管線：**
1. 自動偵測目標路徑的語言與工具配置
2. 執行格式化檢查
3. 執行 Lint 與型別檢查（若有配置）
4. 產出簡潔的修正清單

## 使用情境

- 提交前手動執行完整品質檢查
- 處理遺留程式碼時評估目前品質狀態
- 合併分支後確認整體程式碼品質
- `--fix` 模式自動修正可自動化的格式問題

## 使用範例

```bash
# 檢查整個專案（預設）
/quality-gate

# 檢查特定路徑
/quality-gate src/services/auth.ts

# 自動修正可修復的問題
/quality-gate --fix

# 嚴格模式（警告也視為失敗）
/quality-gate --strict

# 組合使用
/quality-gate src/ --fix --strict
```

**參數說明：**
- `[path|.]`：目標路徑，預設為當前目錄（`.`）
- `--fix`：允許自動格式化/修正（若工具支援）
- `--strict`：在支援的工具中，警告也視為失敗
