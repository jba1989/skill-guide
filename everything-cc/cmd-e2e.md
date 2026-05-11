# /e2e 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/e2e [測試場景描述]`

## 描述功能

呼叫 `e2e-runner` agent，使用 Playwright 生成、維護並執行端對端（E2E）測試。自動分析使用者流程、產生採用 Page Object Model 的測試程式碼、跨多個瀏覽器執行測試、在失敗時捕捉截圖/影片/追蹤記錄，並偵測不穩定的測試（flaky tests）。

## 設計理念

E2E 測試應聚焦在關鍵的使用者旅程（user journeys），驗證前後端整合是否正常運作。`/e2e` 採用 Page Object Model 模式讓測試易於維護，並使用 `data-testid` 屬性作為選擇器而非易變的 CSS class，確保測試的穩定性。

## 使用情境

- 測試關鍵使用者旅程（登入、交易、付款流程）
- 驗證多步驟流程的端對端正確性
- 測試 UI 互動與頁面導航
- 驗證前後端整合
- 準備部署到生產環境前的最後確認

## 使用範例

```
/e2e Test the market search and view flow
```

```
/e2e 測試使用者登入到結帳的完整流程
```

```
/e2e Verify the password reset email flow
```

**執行流程：**
1. 分析使用者流程，識別測試場景
2. 產生採用 Page Object Model 的 Playwright 測試
3. 跨多個瀏覽器執行（Chrome、Firefox、Safari）
4. 失敗時捕捉截圖、影片和追蹤記錄
5. 輸出測試報告並識別不穩定測試

**常用 Playwright 指令：**
```bash
npx playwright test                          # 執行所有 E2E 測試
npx playwright test tests/e2e/login.spec.ts  # 執行特定測試
npx playwright test --headed                 # 顯示瀏覽器視窗
npx playwright test --debug                  # 除錯模式
npx playwright codegen http://localhost:3000 # 錄製生成測試
npx playwright show-report                   # 查看 HTML 報告
```

**測試產物（失敗時自動捕捉）：**
- 截圖（失敗當下的畫面）
- 影片錄製（完整操作過程）
- 追蹤檔案（逐步重播）
- 網路請求記錄

**相關指令：** `/tdd`（單元測試）、`/plan`（識別關鍵流程）
