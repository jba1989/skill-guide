# Writing Hookify Rules

> **Plugin：** hookify
> **呼叫方式：** `/hookify:writing-rules`

## 描述功能

Writing Hookify Rules 提供撰寫 Hookify 規則的完整語法指引和最佳實踐。Hookify 規則是儲存在 `.claude/hookify.{規則名稱}.local.md` 的 Markdown 檔案，定義要監控的模式以及當模式匹配時要顯示的訊息，讓 Claude 在執行可能有問題的操作時能收到警告或被阻止。

## 設計理念

Hookify 的核心理念是「以簡單的 Markdown 檔案取代複雜的 JSON hooks 設定」。規則檔案使用 YAML frontmatter 定義規則屬性，以 Markdown 內容定義觸發訊息，即時生效，無需重啟。

### 規則檔案格式

**基本結構：**

```markdown
---
name: 規則識別符
enabled: true
event: bash|file|stop|prompt|all
pattern: regex-pattern
---

當規則觸發時顯示給 Claude 的訊息。
可使用 Markdown 格式、警告、建議等。
```

### Frontmatter 欄位說明

| 欄位 | 必要 | 說明 |
|------|------|------|
| `name` | 是 | 規則的唯一識別符，使用 kebab-case，以動詞開頭：warn、prevent、block、require、check |
| `enabled` | 是 | `true`（啟用）或 `false`（停用），可切換而不刪除規則 |
| `event` | 是 | 觸發事件類型（見下表） |
| `action` | 否 | `warn`（警告但允許，預設值）或 `block`（阻止操作） |
| `pattern` | 否 | 簡單規則使用，Python regex 語法 |
| `conditions` | 否 | 進階規則使用，支援多條件（所有條件都必須匹配） |

### 事件類型

| 事件 | 觸發時機 | 常見用途 |
|------|---------|---------|
| `bash` | Bash 工具執行指令時 | 攔截危險指令 |
| `file` | Edit、Write、MultiEdit 工具操作時 | 監控程式碼修改 |
| `stop` | Claude 想要停止工作時 | 要求完成清單驗證 |
| `prompt` | 用戶提交 prompt 時 | 生產部署前確認 |
| `all` | 所有事件 | 全局規則 |

### 進階多條件格式

```markdown
---
name: warn-env-file-edits
enabled: true
event: file
conditions:
  - field: file_path
    operator: regex_match
    pattern: \.env$
  - field: new_text
    operator: contains
    pattern: API_KEY
---

你正在將 API key 加入 .env 檔案，請確認此檔案已加入 .gitignore！
```

**條件 field 選項：**
- Bash 事件：`command`
- File 事件：`file_path`、`new_text`、`old_text`、`content`
- Prompt 事件：`user_prompt`

**條件 operator 選項：**
- `regex_match`：正規表達式匹配
- `contains`：包含子字串
- `equals`：完全相符
- `not_contains`：不包含子字串
- `starts_with`：開頭匹配
- `ends_with`：結尾匹配

### 檔案組織規範

**位置：** 所有規則放在專案 `.claude/` 目錄

**命名：** `.claude/hookify.{描述性名稱}.local.md`

**建議加入 .gitignore：** `.claude/*.local.md`

**好的命名範例：**
- `hookify.dangerous-rm.local.md`
- `hookify.console-log.local.md`
- `hookify.require-tests.local.md`
- `hookify.sensitive-files.local.md`

## 使用情境

- 需要了解 Hookify 規則檔案的語法和格式
- 想要手動建立自定義的 hook 規則
- 除錯現有的 hookify 規則（pattern 沒有觸發等問題）
- 學習如何使用進階的多條件規則
- 了解 bash 事件和 file 事件的差異及適用場景

## 使用範例

**範例 1：防止危險 rm 指令**

```
---
name: warn-dangerous-rm
enabled: true
event: bash
pattern: rm\s+-rf
---

警告：偵測到危險的 rm 指令！這個指令可能刪除重要檔案，請確認路徑是否正確。
```

**範例 2：警告 console.log 的使用**

```
---
name: warn-console-log
enabled: true
event: file
pattern: console\.log\(
---

Console.log 已偵測。請記得在提交前移除除錯日誌。
```

**範例 3：停止前要求確認測試**

```
---
name: require-tests-before-stop
enabled: true
event: stop
pattern: .*
---

在結束之前，請確認：
- 已執行測試（npm test）
- 建置成功
- 相關文件已更新
```

**範例 4：生產部署前確認清單**

```
---
name: production-deploy-checklist
enabled: true
event: prompt
conditions:
  - field: user_prompt
    operator: contains
    pattern: deploy to production
---

生產部署確認清單：
- 所有測試通過？
- 已經團隊 review？
- 監控和告警已就緒？
```

### Regex 常用模式速查

| 模式 | 說明 |
|------|------|
| `rm\s+-rf` | 匹配：rm -rf、rm  -rf |
| `console\.log\(` | 匹配：console.log( |
| `chmod\s+777` | 匹配：chmod 777 |
| `API_KEY\s*=` | 匹配：API_KEY=、API_KEY = |
| `\.env$` | 匹配 .env 結尾的檔案路徑 |
| `(warn\|block)\(` | 匹配：warn( 或 block( |

**測試 Regex 模式（使用 Python）：**

```bash
python3 -c "import re; print(re.search(r'your_pattern', 'test text'))"
```

或使用線上工具 regex101.com（選擇 Python flavor）。

### 常見陷阱

**Pattern 太廣泛：**
- 問題：`pattern: log` 會匹配 "login"、"dialog"、"catalog"
- 改善：使用 `console\.log\(`

**Pattern 太具體：**
- 問題：`pattern: rm -rf /tmp` 只匹配特定路徑
- 改善：使用 `rm\s+-rf`

**YAML 跳脫問題：**
- YAML 引號字串中需要雙反斜線：`"\\s"`
- YAML 不加引號時可直接使用：`\s`
- 建議：在 YAML 中使用不加引號的 pattern
