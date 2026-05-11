# /multi-plan 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/multi-plan`

## 描述功能

多模型協作規劃指令。透過上下文擷取 + 雙模型（Codex + Gemini）分析，生成逐步實作計畫。

此指令**只負責規劃，不執行任何程式碼修改**。生成計畫後儲存至 `.claude/plan/` 目錄，用戶確認後再以 `/multi-execute` 執行。

## 設計理念

將「規劃」與「執行」嚴格分離，避免在需求還不明確時就開始撰寫程式碼。規劃階段充分利用多模型的不同專長視角：

- **Codex** 提供後端技術可行性、架構影響、效能考量分析
- **Gemini** 提供 UI/UX 影響、使用者體驗評估
- **Claude** 整合雙方分析，生成統一計畫並交由用戶確認

計畫中包含 `CODEX_SESSION` 和 `GEMINI_SESSION`，供 `/multi-execute` 繼承 session 脈絡，避免重複工作。

## 使用情境

- 開始實作新功能前進行規劃
- 評估複雜需求的技術方案選項
- 全端功能需要前後端協調設計
- 需要多角度技術分析的架構決策

## 使用範例

```bash
# 規劃新功能
/multi-plan add real-time notifications when markets resolve

# 規劃重構
/multi-plan refactor the user service to support multi-tenancy

# 規劃全端功能
/multi-plan implement a shopping cart with persistent storage
```

**輸出格式：**
```markdown
## Implementation Plan: <任務名稱>

### Task Type
- [ ] Frontend (→ Gemini)
- [x] Backend (→ Codex)
- [ ] Fullstack (→ Parallel)

### Technical Solution
<Codex + Gemini 分析整合的最優方案>

### Implementation Steps
1. Step 1 - 預期交付物
2. Step 2 - 預期交付物

### Key Files
| File | Operation | Description |

### Risks and Mitigation

### SESSION_ID (供 /multi-execute 使用)
- CODEX_SESSION: xxx
- GEMINI_SESSION: xxx
```

計畫儲存後，需複製以下指令到新 session 執行：
```bash
/multi-execute .claude/plan/feature-name.md
```
