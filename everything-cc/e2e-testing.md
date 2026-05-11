# E2E Testing

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:e2e-testing`

## 描述功能

使用 Playwright 的完整端對端（E2E）測試模式，涵蓋 Page Object Model（POM）、Playwright 設定、CI/CD 整合、測試產物管理及處理不穩定測試的策略。適合建立穩定、快速且易維護的 E2E 測試套件。

## 設計理念

穩定性優先：使用 Playwright 的自動等待機制而非手動 sleep、等待特定網路回應而非任意 timeout、使用 `data-testid` 選擇器確保測試與 UI 實作細節解耦。Page Object Model 將頁面操作封裝成可重複使用的類別。

## 使用情境

- 為關鍵使用者流程建立 E2E 測試
- 設定 Playwright 測試基礎設施
- 調查測試失敗或不穩定行為
- 整合 E2E 測試至 CI/CD 管線
- 管理測試截圖、影片和追蹤等產物

## 使用範例

### Page Object Model

```typescript
export class ItemsPage {
  readonly page: Page
  readonly searchInput: Locator
  readonly itemCards: Locator

  constructor(page: Page) {
    this.page = page
    this.searchInput = page.locator('[data-testid="search-input"]')
    this.itemCards = page.locator('[data-testid="item-card"]')
  }

  async goto() {
    await this.page.goto('/items')
    await this.page.waitForLoadState('networkidle')
  }

  async search(query: string) {
    await this.searchInput.fill(query)
    await this.page.waitForResponse(resp => resp.url().includes('/api/search'))
  }
}
```

### 測試結構

```typescript
test.describe('Item Search', () => {
  test.beforeEach(async ({ page }) => {
    itemsPage = new ItemsPage(page)
    await itemsPage.goto()
  })

  test('應該依關鍵字搜尋', async ({ page }) => {
    await itemsPage.search('test')
    const count = await itemsPage.getItemCount()
    expect(count).toBeGreaterThan(0)
    await expect(itemsPage.itemCards.first()).toContainText(/test/i)
  })
})
```

### Playwright 設定

```typescript
export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  projects: [
    { name: 'chromium', use: { ...devices['Desktop Chrome'] } },
    { name: 'firefox', use: { ...devices['Desktop Firefox'] } },
    { name: 'webkit', use: { ...devices['Desktop Safari'] } },
    { name: 'mobile-chrome', use: { ...devices['Pixel 5'] } },
  ],
})
```

### 處理不穩定測試

```typescript
// 隔離不穩定測試
test('不穩定：複雜搜尋', async ({ page }) => {
  test.fixme(true, '不穩定 - Issue #123')
})

// 識別不穩定性
// npx playwright test tests/search.spec.ts --repeat-each=10
```

**常見原因與修復：**

```typescript
// 不好：假設元素已就緒
await page.click('[data-testid="button"]')

// 好：自動等待 locator
await page.locator('[data-testid="button"]').click()

// 不好：任意 timeout
await page.waitForTimeout(5000)

// 好：等待特定條件
await page.waitForResponse(resp => resp.url().includes('/api/data'))
```

### CI/CD 整合

```yaml
- run: npx playwright install --with-deps
- run: npx playwright test
  env:
    BASE_URL: ${{ vars.STAGING_URL }}
- uses: actions/upload-artifact@v4
  if: always()
  with:
    name: playwright-report
    path: playwright-report/
    retention-days: 30
```

### 測試報告範本

```markdown
# E2E 測試報告
- 總計：X | 通過：Y (Z%) | 失敗：A | 不穩定：B | 跳過：C

## 失敗測試
### test-name
**檔案：** tests/e2e/feature.spec.ts:45
**錯誤：** 預期元素可見
**截圖：** artifacts/failed.png
```
