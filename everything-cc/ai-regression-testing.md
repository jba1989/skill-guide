# AI Regression Testing

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:ai-regression-testing`

## 描述功能

專為 AI 輔助開發設計的回歸測試策略。核心問題是：當同一個模型既寫程式碼又審查程式碼時，它會帶著相同的假設進行兩個步驟，形成系統性的盲點。此 skill 提供沙盒模式 API 測試（不需要資料庫）、自動化 bug 檢查工作流，以及捕捉 AI 常見回歸模式的具體做法。

## 設計理念

核心問題：

```
AI 寫修復 → AI 審查修復 → AI 說「看起來正確」→ Bug 依然存在
```

AI 最常見的回歸類型是**沙盒/生產路徑不一致**——在生產路徑修復了問題，卻忘記在沙盒路徑做相同的修復（反之亦然）。

解決方案是：**不依賴 AI 自我審查，改用自動化測試**。測試應在 bug 找到後立即撰寫（而不是為從未出錯的程式碼撰寫測試）。

## 使用情境

- AI 代理修改了 API 路由或後端邏輯後
- 發現並修復了 bug 後，需要防止 bug 重新引入
- 專案有沙盒/模擬模式可利用（無需資料庫依賴）
- 執行 `/bug-check` 等審查指令後
- 存在多條程式碼路徑（沙盒 vs 生產、功能旗標等）

## 使用範例

**沙盒模式 API 測試設定（Vitest + Next.js）：**

```typescript
// __tests__/setup.ts
// 強制啟用沙盒模式，不需要資料庫
process.env.SANDBOX_MODE = "true";
process.env.NEXT_PUBLIC_SUPABASE_URL = "";
process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY = "";
```

**回歸測試範例：**

```typescript
// 定義 API 回應必須包含的欄位
const REQUIRED_FIELDS = [
  "id", "email", "full_name", "notification_settings"
];

it("notification_settings 不應為 undefined（BUG-R1 回歸）", async () => {
  const req = createTestRequest("/api/user/profile");
  const res = await GET(req);
  const { json } = await parseResponse(res);
  
  expect("notification_settings" in json.data).toBe(true);
});
```

**常見 AI 回歸模式：**

| 模式 | 說明 | 優先度 |
|------|------|--------|
| 沙盒/生產路徑不一致 | 在生產路徑加了欄位，沙盒路徑忘了加 | 高 |
| SELECT 子句遺漏 | 加了欄位到回應，但忘了在 SELECT 中加入 | 高 |
| 錯誤狀態洩漏 | 發生錯誤時未清除舊資料 | 中 |
| 缺少樂觀更新回滾 | API 失敗時 UI 狀態沒有恢復 | 中 |

**Bug-Check 工作流整合：**

```markdown
<!-- .claude/commands/bug-check.md -->
## Step 1: 自動化測試（必須，不可跳過）
npm run test   # Vitest 測試套件
npm run build  # TypeScript 型別檢查 + 建置

## Step 2: AI 程式碼審查
1. 沙盒/生產路徑一致性
2. API 回應結構是否符合前端期望
3. SELECT 子句完整性

## Step 3: 對每個已修復的 bug 提出回歸測試
```

**核心原則：不追求 100% 覆蓋率，而是追求回歸預防。** 在哪裡找到 bug，就在哪裡寫測試。
