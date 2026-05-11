# /code-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/code-review`

## 描述功能

對尚未提交的變更（uncommitted changes）進行全面的安全性與程式碼品質審查。透過 `git diff --name-only HEAD` 找出已變更的檔案，逐一檢查安全漏洞、程式碼品質問題與最佳實踐，最後產生附有嚴重程度、位置與修復建議的完整報告。

若發現 CRITICAL 或 HIGH 等級的問題，會阻止提交。

## 設計理念

程式碼審查應該在提交前自動完成，而非依賴人工記憶。`/code-review` 將安全性審查、品質檢查和最佳實踐驗證整合成一個步驟，確保每次提交都通過一致的品質門檻。

## 使用情境

- 提交程式碼之前進行最後確認
- 完成新功能實作後的品質把關
- 修復 bug 後確認沒有引入新的安全問題
- 程式碼審查流程的第一道自動化關卡
- 檢查是否有不小心留下的 console.log 或 hardcoded 密鑰

## 使用範例

```
/code-review
```

**檢查項目：**

**安全問題（CRITICAL）：**
- Hardcoded 的憑證、API 金鑰、token
- SQL injection 漏洞
- XSS 漏洞
- 缺少輸入驗證
- 不安全的依賴套件
- Path traversal 風險

**程式碼品質（HIGH）：**
- 函數超過 50 行
- 檔案超過 800 行
- 巢狀深度超過 4 層
- 缺少錯誤處理
- 遺留的 `console.log`
- 遺留的 TODO/FIXME 註解
- 公開 API 缺少 JSDoc

**最佳實踐（MEDIUM）：**
- 使用 mutation（應改為 immutable 模式）
- 程式碼或註解中有 emoji
- 新增程式碼缺少對應測試
- 無障礙性（a11y）問題

**報告格式範例：**
```
[CRITICAL] src/auth.ts:42 - Hardcoded API key found
  Issue: API key hardcoded in source code
  Fix: Move to environment variable

[HIGH] src/users.ts:120 - Function exceeds 50 lines (78 lines)
  Fix: Extract into smaller, focused functions
```
