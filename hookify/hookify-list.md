# Hookify List

> **Plugin：** hookify
> **呼叫方式：** `/hookify:list`

## 描述功能

Hookify List 列出當前專案中所有已設定的 Hookify 規則，提供清楚的摘要表格和個別規則的詳細資訊，讓你快速掌握目前的 hook 設定狀態。

## 設計理念

這個指令透過掃描 `.claude/hookify.*.local.md` 檔案，提取每個規則的關鍵資訊並格式化呈現，幫助用戶在不需要開啟個別設定檔的情況下，迅速了解所有規則的狀態。

### 輸出格式

**摘要表格：**

| 名稱 | 啟用 | 事件 | Pattern | 檔案 |
|------|------|------|---------|------|
| warn-dangerous-rm | 啟用 | bash | `rm\s+-rf` | hookify.dangerous-rm.local.md |
| warn-console-log | 啟用 | file | `console\.log\(` | hookify.console-log.local.md |
| check-tests | 停用 | stop | `.*` | hookify.require-tests.local.md |

**個別規則詳情：**

```
### warn-dangerous-rm
事件：bash
Pattern：rm\s+-rf
訊息："危險指令警告！這個指令可能刪除重要檔案..."

狀態：啟用
檔案：.claude/hookify.dangerous-rm.local.md
```

**操作說明頁尾：**

```
---
修改規則：直接編輯 .local.md 檔案
停用規則：在 frontmatter 設定 enabled: false
啟用規則：在 frontmatter 設定 enabled: true
刪除規則：移除 .local.md 檔案
建立規則：使用 /hookify 指令

提醒：變更即時生效，無需重啟
```

### 找不到規則時的提示

如果沒有任何 hookify 規則，會顯示：
```
## 尚未設定任何 Hookify 規則

開始使用：
1. 使用 /hookify 分析對話並建立規則
2. 或手動建立 .claude/hookify.my-rule.local.md 檔案
3. 參考 /hookify:help 了解更多文件

範例：
/hookify 當我使用 console.log 時警告我
```

## 使用情境

- 想快速查看目前有哪些 hook 規則在運作中
- 確認某個規則是否已建立並啟用
- 整理和審視現有規則，決定哪些需要調整
- 在排解問題前，先確認規則設定是否正確

## 使用範例

**範例 1：查看所有規則**

```
/hookify:list
```

直接執行，列出所有 `.claude/hookify.*.local.md` 中的規則摘要。

**範例 2：搭配 configure 使用**

先用 list 查看規則狀態：
```
/hookify:list
```

找到需要調整的規則後，用 configure 修改：
```
/hookify:configure
```
