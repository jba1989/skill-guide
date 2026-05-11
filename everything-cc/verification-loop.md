# 驗證循環

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:verification-loop`

## 描述功能

為 Claude Code Session 提供完整的驗證系統。在完成功能或重大程式碼變更後、建立 PR 前，確保品質閘門通過。

## 設計理念

- 六個驗證階段，確保多面向的程式碼品質
- 產生結構化的驗證報告，清楚顯示通過/失敗狀態
- 補充 PostToolUse Hook（Hook 即時捕捉問題；此技能提供全面審查）
- 支援連續模式，在長時間 Session 中定期執行

## 使用情境

- 完成功能或重大程式碼變更後
- 建立 PR 前
- 需要確保品質閘門通過時
- 重構後

## 使用範例

### 六個驗證階段

**階段 1：建置驗證**
```bash
npm run build 2>&1 | tail -20
```
建置失敗則停止，先修復。

**階段 2：型別檢查**
```bash
npx tsc --noEmit 2>&1 | head -30  # TypeScript
pyright . 2>&1 | head -30          # Python
```

**階段 3：Lint 檢查**
```bash
npm run lint 2>&1 | head -30      # JavaScript/TypeScript
ruff check . 2>&1 | head -30      # Python
```

**階段 4：測試套件**
```bash
npm run test -- --coverage 2>&1 | tail -50
# 目標：最低 80% 覆蓋率
```

**階段 5：安全掃描**
```bash
# 檢查機密
grep -rn "sk-" --include="*.ts" --include="*.js" .
grep -rn "api_key" --include="*.ts" --include="*.js" .

# 檢查 console.log
grep -rn "console.log" --include="*.ts" --include="*.tsx" src/
```

**階段 6：差異審查**
```bash
git diff --stat
git diff HEAD~1 --name-only
```

審查每個已變更的檔案：
- 無意外的變更
- 缺少錯誤處理
- 潛在的邊緣案例

### 驗證報告格式

```
驗證報告
==================

建置：     [通過/失敗]
型別：     [通過/失敗]（X 個錯誤）
Lint：     [通過/失敗]（X 個警告）
測試：     [通過/失敗]（X/Y 通過，Z% 覆蓋率）
安全：     [通過/失敗]（X 個問題）
差異：     [X 個檔案變更]

整體：   [準備好/尚未準備好]提交 PR

待修復問題：
1. ...
2. ...
```

### 連續模式

在長時間 Session 中，每 15 分鐘或重大變更後執行驗證：

- 完成每個函式後
- 完成一個元件後
- 移至下一個任務前

```markdown
執行：/verify
```
