# 技能合規性測量

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:skill-comply`

## 描述功能

透過以下方式測量 Coding Agent 是否實際遵循技能、規則或 Agent 定義：
1. 從任何 `.md` 檔案自動產生預期行為序列（規格）
2. 以遞減提示詞嚴格度（支持性 → 中性 → 競爭性）自動產生場景
3. 執行 `claude -p` 並透過 stream-json 擷取工具呼叫軌跡
4. 使用 LLM（而非 Regex）對照規格步驟分類工具呼叫
5. 確定性地檢查時序順序
6. 產生含規格、提示詞和時間軸的自包含報告

## 設計理念

- **提示詞獨立性**：測量即使提示詞沒有明確說明，技能/規則是否仍被遵循
- 自動化合規測量，減少手動審查負擔
- 提供可量化的合規率和工具呼叫時間軸
- 支援技能、規則和 Agent 定義三種目標類型

## 使用情境

- 使用者執行 `/skill-comply <path>`
- 使用者問「這個規則實際上有被遵循嗎？」
- 新增規則/技能後，驗證 Agent 的合規性
- 作為品質維護的定期審查

## 使用範例

### 支援的目標

- **技能** (`skills/*/SKILL.md`)：工作流程技能，如 search-first、TDD 指南
- **規則** (`rules/common/*.md`)：強制規則，如 testing.md、security.md
- **Agent 定義** (`agents/*.md`)：Agent 在預期時是否被呼叫

### 使用指令

```bash
# 完整執行
uv run python -m scripts.run ~/.claude/rules/common/testing.md

# 乾燥執行（無成本，僅顯示規格和場景）
uv run python -m scripts.run --dry-run ~/.claude/skills/search-first/SKILL.md

# 自訂模型
uv run python -m scripts.run --gen-model haiku --model sonnet <path>
```

### 場景嚴格度等級

| 等級 | 類型 | 說明 |
|------|------|------|
| 1 | 支持性 | 提示詞明確提及要遵循的技能/規則 |
| 2 | 中性 | 提示詞不提及，但不反對 |
| 3 | 競爭性 | 提示詞可能引導採用不同方法 |

### 報告內容

報告自包含，包含：
1. 預期行為序列（自動產生的規格）
2. 場景提示詞（每個嚴格度等級的詢問內容）
3. 每個場景的合規分數
4. 含 LLM 分類標籤的工具呼叫時間軸

**進階（選用）**：對合規率低的步驟，報告也提供 Hook 提升建議。主要價值在於合規可視性本身。
