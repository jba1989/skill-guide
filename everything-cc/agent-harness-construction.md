# Agent Harness Construction

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:agent-harness-construction`

## 描述功能

此 skill 提供設計與優化 AI 代理行動空間（action space）、工具定義（tool definitions）和觀察格式（observation formatting）的指引，目的在提高代理任務完成率。涵蓋行動空間設計、工具粒度規則、觀察回應格式、錯誤恢復契約，以及上下文預算管理。

## 設計理念

代理輸出品質受四個核心維度制約：
1. **行動空間品質**：工具名稱是否穩定、輸入 schema 是否明確
2. **觀察品質**：工具回應是否包含足夠的狀態資訊供後續決策
3. **錯誤恢復品質**：每個錯誤路徑是否有清晰的根因提示與重試指引
4. **上下文預算品質**：系統提示是否精簡，避免無謂的 token 消耗

架構模式建議採用混合策略：以 ReAct 做探索性規劃，搭配型別化工具執行（function-calling）。

## 使用情境

- 改善代理的規劃、工具呼叫、錯誤恢復與收斂完成的能力
- 設計新的代理工具集（toolset）時需要確保工具邊界清晰
- 發現代理頻繁重試、工具語義重疊或輸出無法解析時進行診斷
- 評估代理效能基準（完成率、每次任務重試次數、pass@1 vs pass@3）

## 使用範例

**工具回應格式設計（每個工具回應應包含）：**

```json
{
  "status": "success | warning | error",
  "summary": "一行摘要說明結果",
  "next_actions": ["可執行的後續步驟"],
  "artifacts": ["相關檔案路徑或 ID"]
}
```

**錯誤恢復契約（每個錯誤路徑應包含）：**

- 根因提示（root cause hint）
- 安全的重試指令（safe retry instruction）
- 明確的停止條件（explicit stop condition）

**工具粒度選擇原則：**
- 高風險操作（部署、資料庫遷移、權限變更）使用微工具（micro-tools）
- 常見的讀取/編輯/搜尋迴圈使用中型工具（medium tools）
- 僅在往返開銷是主要成本時使用巨集工具（macro-tools）

**反面模式（應避免）：**
- 語義重疊的工具過多
- 缺乏恢復提示的不透明工具輸出
- 錯誤輸出沒有後續步驟建議
- 在上下文中塞入不相關的參考資料
