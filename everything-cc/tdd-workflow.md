# TDD 工作流程

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:tdd-workflow`

## 描述功能

確保所有程式碼開發遵循 TDD 原則並具有完整測試覆蓋率的技能。包含單元測試、整合測試和 E2E 測試（Playwright），最低覆蓋率 80%。

## 設計理念

- **測試先於程式碼** — 永遠先寫測試，再實作程式碼讓測試通過
- 三種測試類型全部必要（單元、整合、E2E）
- 測試行為和使用者可見的輸出，而非實作細節
- 測試應快速、獨立、確定性

## 使用情境

- 撰寫新功能或功能性需求
- 修復 Bug 或問題
- 重構現有程式碼
- 新增 API 端點
- 建立新元件

## 使用範例

### TDD 工作流程步驟

**步驟 1：撰寫使用者旅程**
```
作為 [角色]，我希望 [動作]，以便 [效益]
```

**步驟 2：產生測試案例**
```typescript
describe('語意搜尋', () => {
  it('針對查詢回傳相關市場', async () => { /* 測試 */ })
  it('優雅地處理空查詢', async () => { /* 邊緣案例 */ })
  it('Redis 不可用時回退到子字串搜尋', async () => { /* 回退行為 */ })
  it('依相似度分數排序結果', async () => { /* 排序邏輯 */ })
})
```

**步驟 3：執行測試（應失敗）**

**步驟 4：實作程式碼**（讓測試通過的最小程式碼）

**步驟 5：再次執行測試（應通過）**

**步驟 6：重構**（保持測試綠色）

**步驟 7：驗證覆蓋率**（80%+）

### E2E 測試模式（Playwright）

```typescript
test('使用者可以搜尋和過濾市場', async ({ page }) => {
  await page.goto('/')
  await page.click('a[href="/markets"]')

  // 搜尋市場
  await page.fill('input[placeholder="Search markets"]', 'election')
  await page.waitForTimeout(600)  // 等待防抖

  const results = page.locator('[data-testid="market-card"]')
  await expect(results).toHaveCount(5, { timeout: 5000 })
})
```

### 覆蓋率驗證

```json
{
  "jest": {
    "coverageThresholds": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

### 要避免的常見測試錯誤

| 錯誤做法 | 正確做法 |
|---------|---------|
| 測試實作細節（內部狀態）| 測試使用者可見行為 |
| 使用脆弱的 CSS 選擇器 | 使用語意選擇器（role、text、data-testid）|
| 測試彼此依賴 | 每個測試自行設定資料 |
| 不清理 Side Effects | 測試後清理，無 Side Effects |

### 持續測試

```bash
# 開發中觀察模式
npm test -- --watch

# CI/CD 整合
npm test -- --coverage
```
