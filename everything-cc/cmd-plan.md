# /plan 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/plan`

## 描述功能

呼叫 **planner** agent，在撰寫任何程式碼之前先建立完整的實作計畫。計畫包含：需求陳述、風險評估、分階段實作步驟，並在獲得用戶明確確認前不執行任何程式碼修改。

## 設計理念

「先計畫，後執行」是避免大規模重工的關鍵原則。此指令強制在動手寫程式碼前先建立共識，確保：
- 需求被正確理解並明確陳述
- 潛在風險提前被識別
- 實作步驟有清晰的分解
- 用戶有機會在執行前調整方向

**重要**：Planner agent 在用戶明確以「yes」、「proceed」等肯定回應前，**不會撰寫任何程式碼**。

## 使用情境

- 開始一個新功能的開發
- 進行重大的架構調整
- 複雜的重構工作
- 多個檔案或元件會受影響的改動
- 需求不明確或模糊時

## 使用範例

```bash
# 功能開發計畫
/plan Add real-time notifications when markets resolve

# 架構改動計畫
/plan Migrate from REST to GraphQL for the user API

# 重構計畫
/plan Refactor the authentication module to use dependency injection
```

**輸出格式範例：**
```markdown
# Implementation Plan: Real-Time Market Resolution Notifications

## Requirements Restatement
- 當用戶關注的市場結算時發送通知
- 支援多種通知渠道（站內、Email、Webhook）

## Implementation Phases

### Phase 1: Database Schema
### Phase 2: Notification Service
### Phase 3: Integration Points
### Phase 4: Frontend Components

## Dependencies
## Risks
- HIGH: Email deliverability
- MEDIUM: Performance with 1000+ users

## Estimated Complexity: MEDIUM

**WAITING FOR CONFIRMATION**: Proceed with this plan? (yes/no/modify)
```

**搭配使用：**
- 確認計畫後，使用 `/tdd` 以測試驅動開發方式實作
- 實作完成後，使用 `/code-review` 審查程式碼
