# Test-Driven Development

> **Plugin：** superpowers
> **呼叫方式：** `/superpowers:test-driven-development` 或在實作任何功能或修復 bug 前自動觸發

## 描述功能

強制執行測試驅動開發（TDD）的鐵律：先寫失敗的測試，再寫最小實作，最後重構。確保每一行產品程式碼都有對應的測試先行，並且親眼見證測試從失敗變為通過。

核心循環：RED（寫失敗的測試）→ 驗證失敗 → GREEN（寫最小實作）→ 驗證通過 → REFACTOR（清理）→ 重複。

## 設計理念

**鐵律：沒有失敗的測試，就不能有任何產品程式碼。**

TDD 的精髓不只是「先測試後實作」，而是**親眼目睹測試失敗**。如果沒看到測試失敗，就不知道它是否真的在測試正確的事情。

設計上刻意對抗常見的合理化藉口：
- 「太簡單不需要測試」→ 簡單的程式碼也會出問題
- 「之後再補測試」→ 事後補的測試通過不代表任何意義
- 「已手動測試過了」→ 手動測試是臨時的，不可重現

若違反 TDD（先寫了產品程式碼），必須刪除程式碼重新開始，不可以「參考」保留。

## 使用情境

- 實作任何新功能或新方法時
- 修復任何 bug 時（先寫重現 bug 的測試）
- 重構既有程式碼時
- 修改現有行為時

**例外情況（需與使用者確認）：**
- 一次性原型
- 自動生成的程式碼
- 設定檔

## 使用範例

**範例 1：新功能的完整 TDD 循環**
```typescript
// RED - 寫失敗的測試
test('retries failed operations 3 times', async () => {
  let attempts = 0;
  const operation = () => {
    attempts++;
    if (attempts < 3) throw new Error('fail');
    return 'success';
  };
  const result = await retryOperation(operation);
  expect(result).toBe('success');
  expect(attempts).toBe(3);
});

// 執行確認失敗
// $ npm test → FAIL: retryOperation is not defined

// GREEN - 最小實作
async function retryOperation<T>(fn: () => Promise<T>): Promise<T> {
  for (let i = 0; i < 3; i++) {
    try { return await fn(); }
    catch (e) { if (i === 2) throw e; }
  }
  throw new Error('unreachable');
}

// 執行確認通過
// $ npm test → PASS
```

**範例 2：Bug 修復**
```typescript
// 先寫重現 bug 的測試
test('rejects empty email', async () => {
  const result = await submitForm({ email: '' });
  expect(result.error).toBe('Email required');
});

// 確認測試失敗後，再修復實作
```

**範例 3：違反 TDD 時的處置**
```
發現先寫了產品程式碼：
「違反了 TDD 原則。必須刪除這些程式碼並重新開始。
不可保留為'參考'，刪除就是刪除。」
```

## 注意事項

- 測試必須測試**真實行為**，而非 mock 的行為
- 好的測試名稱描述行為，如 `'retries failed operations 3 times'`
- 每個測試只測試一件事，若名稱含有「and」就應該拆分
- GREEN 階段只寫最小實作，不加任何「未來可能需要」的功能（YAGNI）
- REFACTOR 階段不加新行為，只改善程式碼品質
- 若測試難以撰寫，通常是設計問題：難以測試 = 難以使用，考慮簡化介面
- 完成前的檢查清單：每個新函式都有測試、親眼見證失敗、親眼見證通過、所有測試通過、無錯誤警告
