# /multi-backend 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/multi-backend`

## 描述功能

以 Codex 為主導的後端開發工作流程，透過多模型協作完成後端任務。流程包含六個階段：Research（研究）→ Ideation（構思）→ Plan（規劃）→ Execute（執行）→ Optimize（優化）→ Review（審查）。

Codex 為後端邏輯的權威模型，Gemini 提供輔助參考，Claude 本身擔任協調者、規劃者與程式碼實作者。

## 設計理念

後端開發需要嚴謹的架構思維與邏輯推理能力。本指令採用「多模型分工」的設計：
- **Codex** 負責技術可行性分析與後端架構規劃（信任度高）
- **Gemini** 提供前端視角作為參考（僅供參考，非決策依據）
- **Claude** 統籌協調並執行所有程式碼修改

外部模型（Codex/Gemini）**完全沒有檔案系統寫入權限**，所有程式碼修改由 Claude 執行，確保品質控制。

## 使用情境

- 設計與實作 REST API 端點
- 實作複雜演算法或業務邏輯
- 資料庫查詢優化
- 後端服務架構設計
- 需要多角度技術評估的後端任務

## 使用範例

```bash
# 實作 API 功能
/multi-backend implement user authentication with JWT tokens

# 資料庫優化
/multi-backend optimize the product search query for large datasets

# 業務邏輯實作
/multi-backend implement order processing workflow with inventory check
```

**執行流程：**
1. `[Mode: Research]` — 收集程式碼上下文，評估需求完整度
2. `[Mode: Ideation]` — Codex 分析技術可行性，提出至少 2 個方案
3. `[Mode: Plan]` — Codex 制定實作計畫，Claude 整合後請用戶確認
4. `[Mode: Execute]` — Claude 依計畫撰寫程式碼
5. `[Mode: Optimize]` — Codex 審查程式碼品質與安全性
6. `[Mode: Review]` — 最終驗證與測試
