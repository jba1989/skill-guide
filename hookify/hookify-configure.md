# Hookify Configure

> **Plugin：** hookify
> **呼叫方式：** `/hookify:configure`

## 描述功能

Hookify Configure 提供互動式介面來啟用或停用現有的 Hookify 規則，無需手動編輯設定檔。它會掃描所有規則，顯示目前狀態，讓用戶透過多選選單切換規則的啟用狀態。

## 設計理念

這個指令採用互動式問答方式，讓用戶能夠直觀地管理規則狀態，避免直接編輯 frontmatter 時可能出現的語法錯誤，同時提供清楚的切換確認。

### 工作流程

1. **掃描規則**：找出所有 `.claude/hookify.*.local.md` 檔案
2. **讀取狀態**：提取每個規則的名稱和 `enabled` 欄位
3. **互動選擇**：顯示多選問題，讓用戶勾選要切換的規則
4. **套用變更**：自動切換選中規則的狀態（啟用 → 停用，停用 → 啟用）
5. **確認結果**：顯示所有變更的摘要

### 互動介面格式

選項格式：
```
warn-dangerous-rm（目前：啟用）
  偵測到 rm -rf 指令時發出警告

warn-console-log（目前：停用）
  偵測到 console.log 時發出警告

require-tests（目前：啟用）
  停止前確認測試已執行
```

**切換邏輯：**
- 選中的規則會被切換：啟用 → 停用，停用 → 啟用
- 未選中的規則保持原狀不變

**確認訊息格式：**
```
## Hookify 規則已更新

已啟用：
- warn-console-log

已停用：
- warn-dangerous-rm

未變更：
- require-tests

變更即時生效，無需重啟
```

## 使用情境

- 臨時停用某個規則（例如需要執行一次性的危險指令）
- 重新啟用之前暫停的規則
- 批次管理多個規則的啟用狀態
- 不想手動編輯 YAML frontmatter 時

## 使用範例

**範例 1：切換規則狀態**

```
/hookify:configure
```

執行後會顯示所有規則的選單，用戶可多選要切換的規則。

**範例 2：搭配 list 使用的完整流程**

先查看目前規則：
```
/hookify:list
```

決定要調整的規則後：
```
/hookify:configure
```

選擇要切換的規則，確認後即時生效。

### 手動編輯方式

如果不想用互動介面，也可以直接編輯設定檔：

**停用規則：**
```yaml
# 找到對應的 .claude/hookify.xxx.local.md
# 將 enabled: true 改為 enabled: false
```

**永久移除規則：**
```bash
rm .claude/hookify.rule-name.local.md
```

### 重要注意事項

- 變更在下次工具使用時立即生效，無需重啟
- 也可以直接編輯 `.claude/hookify.*.local.md` 檔案
- 要永久移除規則，直接刪除對應的 `.local.md` 檔案
- 使用 `/hookify:list` 可查看所有規則的現況
