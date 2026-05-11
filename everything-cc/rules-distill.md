# 規則提煉

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:rules-distill`

## 描述功能

掃描已安裝的技能，提取出現在多個技能中的跨切關注點（Cross-cutting Concerns）原則，並將其提煉為規則——附加到現有規則檔案、修訂過時內容，或建立新規則檔案。採用「確定性收集 + LLM 判斷」原則。

## 設計理念

- 腳本確保全面性收集，LLM 負責上下文判斷
- 只有在至少 2 個技能中出現的原則才提升為規則
- 原則必須是可操作的行為變更（「要做 X」或「不要做 Y」）
- 永不自動修改規則，始終需要使用者批准

## 使用情境

- 定期維護規則（月度或安裝新技能後）
- 在 skill-stocktake 發現應成為規則的模式後
- 當規則感覺相對於正在使用的技能不夠完整時

## 使用範例

### 執行流程

```bash
# 呼叫技能
/rules-distill
```

**階段 1：清單（確定性收集）**
```bash
bash ~/.claude/skills/rules-distill/scripts/scan-skills.sh
bash ~/.claude/skills/rules-distill/scripts/scan-rules.sh
```

**階段 2：交叉閱讀、匹配和裁決（LLM 判斷）**
- 按主題群組（主題叢集）將技能分批
- 每批以子 Agent 分析，提供完整規則文字
- 跨批次合併候選項，去重並確認「2+ 技能」要求

**階段 3：使用者審查與執行**
- 呈現摘要表格
- 使用者批准、修改或跳過每個候選項

### 裁決類型

| 裁決 | 含義 |
|------|------|
| **Append** | 附加到現有規則檔案的現有章節 |
| **Revise** | 修正不準確或不足的現有規則內容 |
| **New Section** | 在現有規則檔案中新增章節 |
| **New File** | 建立新規則檔案 |
| **Already Covered** | 現有規則已涵蓋（可能措辭不同）|
| **Too Specific** | 應留在技能層級 |

### 候選項納入標準

候選項只有在**所有**這些條件都成立時才納入：
1. **出現在 2+ 個技能中**
2. **可操作的行為變更**（可寫成「做 X」或「不做 Y」）
3. **明確的違規風險**（忽略此原則會出什麼問題）
4. **未在現有規則中涵蓋**

### 範例輸出

```
規則提煉報告

摘要
技能掃描：56 個 | 規則：22 個檔案 | 候選項：4 個

# | 原則               | 裁決        | 目標                        | 信心
1  | LLM 輸出驗證       | New Section | coding-style.md             | high
2  | 定義迭代終止條件   | New Section | coding-style.md             | high
3  | 在階段邊界壓縮上下文 | Append    | performance.md §Context Window | high

每個候選項之後需批准、修改或跳過
```
