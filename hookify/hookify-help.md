# Hookify Help

> **Plugin：** hookify
> **呼叫方式：** `/hookify:help`

## 描述功能

Hookify Help 提供 hookify 插件的完整使用說明，包含工作原理、可用指令、設定方式、常見使用案例和問題排解指引。

## 設計理念

Hookify 讓用戶能夠用簡單的 Markdown 規則檔案來防止 Claude Code 在工作時出現不想要的行為。相較於手動編輯複雜的 `hooks.json` 設定，Hookify 提供更直觀的規則設定方式。

### 工作原理

Hookify 安裝通用的 hooks，監聽以下事件：
- **PreToolUse**：任何工具執行前（Bash、Edit、Write 等）
- **PostToolUse**：工具執行後
- **Stop**：Claude 想要停止工作時
- **UserPromptSubmit**：用戶提交 prompt 時

這些 hooks 會讀取 `.claude/hookify.*.local.md` 設定檔，檢查是否有規則匹配當前操作。

### 設定方式

在 `.claude/hookify.{規則名稱}.local.md` 建立規則檔案：

```
---
name: warn-dangerous-rm
enabled: true
event: bash
pattern: rm\s+-rf
---

偵測到危險的 rm 指令！請確認路徑後再執行。
```

**關鍵欄位：**
- `name`：規則的唯一識別符
- `enabled`：啟用（true）或停用（false）
- `event`：bash、file、stop、prompt 或 all
- `pattern`：要匹配的 regex 模式

訊息內容（frontmatter 之後的 Markdown）就是規則觸發時 Claude 看到的內容。

### 可用指令

| 指令 | 功能 |
|------|------|
| `/hookify` | 從對話分析或明確指示建立 hooks |
| `/hookify:help` | 顯示此說明頁面 |
| `/hookify:list` | 列出所有已設定的 hooks |
| `/hookify:configure` | 互動式啟用/停用現有 hooks |
| `/hookify:writing-rules` | 查看規則撰寫的詳細語法指引 |

## 使用情境

- 第一次使用 hookify，需要了解整體運作方式
- 想快速了解有哪些指令可用
- 遇到 hook 不觸發等問題，需要排解
- 需要了解 warn 和 block 的差異

## 使用範例

**範例 1：建立第一個規則（透過指令）**

```
/hookify 當我嘗試執行 rm -rf 時警告我
```

**範例 2：手動建立規則（指定行為）**

建立 `.claude/hookify.warn-rm.local.md`：
```
---
name: warn-rm
enabled: true
event: bash
pattern: rm\s+-rf
---

危險指令警告：請確認路徑後再執行 rm -rf。
```

**範例 3：分析對話並自動建立規則**

```
/hookify
```

不帶參數時，hookify 會分析最近的對話，找出你曾表達不滿或糾正過的行為，自動建立對應規則。

### 重要注意事項

- **即時生效**：Hookify 規則在下次工具使用時立即生效，無需重啟
- **警告或阻止**：規則可設為 `action: warn`（允許但顯示訊息）或 `action: block`（阻止操作）
- **檔案位置**：規則必須放在 `.claude/hookify.*.local.md`，建議加入 `.gitignore`
- **停用規則**：在 frontmatter 設定 `enabled: false` 即可暫時停用

### 問題排解

**Hook 沒有觸發：**
1. 確認規則檔案在 `.claude/` 目錄中
2. 確認 frontmatter 中 `enabled: true`
3. 確認 pattern 是有效的 regex
4. 測試 pattern：`python3 -c "import re; print(re.search(r'pattern', 'test_text'))"`
5. 規則即時生效，不需要重啟

**Pattern 不匹配：**
1. 單獨測試 regex
2. 檢查 YAML 跳脫問題（建議使用不加引號的 pattern）
3. 先用簡單模式測試，再逐步細化

**匯入錯誤：**
1. 確認 Python 3 可用：`python3 --version`
2. 確認 hookify 插件安裝正確
