# Hookify

> **Plugin：** hookify
> **呼叫方式：** `/hookify:hookify` 或 `/hookify`

## 描述功能

Hookify 是核心指令，能夠從對話分析或明確的用戶指示中，自動建立 hook 規則來防止不想要的行為。它可以：

- 分析對話歷史，找出用戶曾表達不滿或糾正過的行為
- 根據明確指示建立對應的規則
- 互動式確認要建立哪些規則，以及要「警告」還是「阻止」
- 自動在 `.claude/` 目錄中建立規則檔案

## 設計理念

Hookify 的核心概念是「從對話中學習」——當用戶曾經糾正 Claude 的某個行為，或明確表示不希望某件事發生，Hookify 就能將這個偏好持久化為規則，讓未來的工作階段都能遵守。

### 工作流程

**步驟一：蒐集行為資訊**

- 若有帶參數（`/hookify 不要使用 console.log`）：分析該具體指示，同時回顧最近對話作為補充情境
- 若無參數（`/hookify`）：啟動對話分析代理，掃描用戶訊息中的挫折信號

**對話分析找尋：**
- 明確的避免請求（「不要做 X」、「停止做 Y」）
- 糾正或撤銷操作（用戶修正 Claude 的行為）
- 挫折反應（「為什麼你要做 X？」、「我沒有要這樣」）
- 重複出現的問題（同一個問題多次發生）

**步驟二：呈現發現給用戶**

用多選問題讓用戶確認：
- 哪些行為要建立規則（最多 4 個選項）
- 每個規則要「警告」還是「阻止」
- Pattern 是否需要調整

**步驟三：生成規則檔案**

在 `.claude/hookify.{規則名稱}.local.md` 建立規則，規則名稱使用 kebab-case，以動詞開頭（block、warn、prevent、require）。

**步驟四：確認並通知**

列出所有建立的檔案，並確認：**規則即時生效，無需重啟！**

### 規則命名慣例

- `block-dangerous-rm`：阻止危險的 rm 指令
- `warn-console-log`：警告 console.log 的使用
- `require-tests-before-stop`：停止前要求確認測試
- `prevent-env-edits`：防止編輯 .env 檔案

## 使用情境

- 剛剛被 Claude 做了某件不想要的事，想防止再次發生
- 有明確的規範要讓 Claude 遵守（例如：不要用 console.log）
- 想讓目前工作階段的規範持久化到未來的工作階段
- 有多個想要設定的行為規範，想一次批次建立

## 使用範例

**範例 1：帶明確指示**

```
/hookify 不要在生產程式碼中使用 console.log
```

Hookify 會：
1. 分析你的需求
2. 詢問：警告還是阻止？
3. 建立 `.claude/hookify.warn-console-log.local.md`
4. 確認規則已建立並即時生效

**範例 2：不帶參數，分析對話**

```
/hookify
```

Hookify 會回顧最近的對話，找出你曾糾正或抱怨的行為，然後詢問你要對哪些行為建立規則。

**範例 3：防止危險指令**

```
/hookify 在執行 rm -rf 前一定要先問我
```

建立的規則：
```
---
name: warn-dangerous-rm
enabled: true
event: bash
pattern: rm\s+-rf
action: warn
---

你要求在使用 rm -rf 前先確認。請驗證路徑是否正確。
```

**範例 4：停止前的完成清單**

```
/hookify 在停止工作前，確認我有跑過測試
```

建立的規則：
```
---
name: require-tests-before-stop
enabled: true
event: stop
pattern: .*
---

在結束前，請確認是否已執行測試（npm test 或等效指令）。
```

### 重要注意事項

- **檔案位置**：規則建立在當前工作目錄的 `.claude/` 資料夾，不是 plugin 目錄
- **即時生效**：建立後立即在下次工具使用時生效
- **Regex 語法**：使用 Python regex 語法
- **Action 類型**：`warn`（預設，允許但顯示訊息）或 `block`（阻止執行）
