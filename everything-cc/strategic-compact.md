# 戰略性壓縮

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:strategic-compact`

## 描述功能

在工作流程的邏輯節點建議手動 `/compact`，而非依賴任意的自動壓縮。透過 Hook 追蹤工具呼叫次數，在達到設定門檻時建議壓縮時機，並在之後定期提醒。

## 設計理念

- 自動壓縮往往在任務中途觸發，導致重要上下文遺失
- 在邏輯邊界壓縮（研究後、里程碑完成後、切換任務前）可保留最重要的資訊
- 壓縮前保存重要上下文到檔案或 Memory，確保資訊不遺失
- 了解哪些內容在壓縮後存活，有助於安心壓縮

## 使用情境

- 執行接近上下文限制的長時間 Session（200K+ tokens）
- 處理多階段任務（研究 → 計畫 → 實作 → 測試）
- 在同一 Session 中切換不相關的任務
- 完成重大里程碑並開始新工作後
- 回應速度變慢或一致性降低時（上下文壓力）

## 使用範例

### Hook 設定

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      },
      {
        "matcher": "Write",
        "hooks": [{ "type": "command", "command": "node ~/.claude/skills/strategic-compact/suggest-compact.js" }]
      }
    ]
  }
}
```

### 壓縮決策指南

| 階段轉換 | 壓縮？ | 原因 |
|---------|-------|------|
| 研究 → 規劃 | 是 | 研究上下文龐大；計畫是精煉的輸出 |
| 規劃 → 實作 | 是 | 計畫已在 TodoWrite 或檔案中；釋放上下文給程式碼 |
| 實作 → 測試 | 可能 | 如果測試引用最近的程式碼則保留；否則壓縮 |
| 除錯 → 下一個功能 | 是 | 除錯軌跡污染不相關工作的上下文 |
| 實作中途 | 否 | 遺失變數名稱、檔案路徑和部分狀態代價高昂 |

### 壓縮後存活的內容

| 存活 | 遺失 |
|------|------|
| CLAUDE.md 指令 | 中間推理和分析 |
| TodoWrite 任務清單 | 之前讀取的檔案內容 |
| Memory 檔案 | 多步驟對話上下文 |
| Git 狀態（提交、分支）| 工具呼叫歷史和計數 |
| 磁碟上的檔案 | 口頭表達的使用者偏好 |

### 最佳實踐

1. 規劃完成後壓縮 — 一旦計畫確定在 TodoWrite 中
2. 除錯後壓縮 — 清除錯誤解決上下文
3. 實作中途不壓縮 — 保留相關變更的上下文
4. 壓縮前先寫入 — 將重要上下文儲存到檔案或 Memory
5. 使用帶摘要的 `/compact` — 例如：`/compact 下一步專注實作認證中介層`
