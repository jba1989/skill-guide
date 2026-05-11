# Writing Plans

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:writing-plans` 或由 brainstorming skill 自動銜接

## 描述功能

為多步驟任務撰寫完整的實作計畫。假設執行計畫的工程師對程式碼庫幾乎一無所知，因此計畫必須包含所有必要資訊：要修改哪些檔案、完整的程式碼、測試方法、如何驗證。計畫以細粒度的任務拆解呈現，並附上完整的步驟與指令。

每個計畫儲存至 `docs/superpowers/plans/YYYY-MM-DD-<feature-name>.md`。

## 設計理念

計畫遵循 **DRY、YAGNI、TDD、頻繁提交** 四大原則。最重要的是「零假設」——計畫必須完整到讓任何具備基本技能的工程師（或 AI）都能獨立執行，不需要對程式碼庫有任何先驗知識。

每個步驟都需要是 2-5 分鐘內可完成的單一動作，並包含：
- 寫失敗的測試
- 執行測試確認失敗
- 寫最小實作
- 執行測試確認通過
- 提交

計畫中不允許任何佔位符或含糊描述（如 "TBD"、"適當的錯誤處理"），每個步驟必須包含實際的程式碼。

## 使用情境

- 在 brainstorming 完成、設計規格確認後，準備開始撰寫實作計畫
- 收到需求或規格，需要在動任何程式碼前先整理出結構化的執行計畫
- 需要讓 AI subagent 執行實作時，提供清晰的執行依據

## 使用範例

**範例 1：新功能實作**
```markdown
# 通知系統 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development

**Goal:** 實作 WebSocket 即時通知系統
**Architecture:** 使用 Socket.io 建立雙向連線，通知儲存於 Redis
**Tech Stack:** Node.js, Socket.io, Redis, TypeScript

---

### Task 1: WebSocket 連線管理器

**Files:**
- Create: `src/notifications/connection-manager.ts`
- Test: `tests/notifications/connection-manager.test.ts`

- [ ] **Step 1: 寫失敗的測試**
  ```typescript
  test('manages active connections', () => {
    const manager = new ConnectionManager();
    manager.add('user-1', mockSocket);
    expect(manager.get('user-1')).toBe(mockSocket);
  });
  ```
- [ ] **Step 2: 執行確認失敗**
  執行：`npx jest connection-manager.test.ts`
  預期：FAIL - ConnectionManager not defined
```

**範例 2：計畫完成後提供執行選項**
```
計畫已儲存至 docs/superpowers/plans/feature-plan.md

兩種執行方式：
1. Subagent 驅動（建議）- 每個任務派發獨立 subagent，快速迭代
2. 內嵌執行 - 在此 session 使用 executing-plans 執行，有檢查點
```

## 注意事項

- 計畫必須以固定的標頭格式開頭，包含目標、架構說明、技術棧
- 若規格涵蓋多個獨立子系統，應拆分為多份計畫，每份獨立可執行
- 每個步驟必須包含實際程式碼，不可有「自行填入」的空格
- 完成計畫後必須自我審查：確認規格覆蓋、無佔位符、型別一致性
- 計畫完成後提供兩個執行選項：`subagent-driven-development`（建議）或 `executing-plans`
