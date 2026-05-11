# 技能盤點

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:skill-stocktake`

## 描述功能

稽核所有 Claude 技能和指令的品質，使用品質清單加上 AI 整體判斷。支援兩種模式：**快速掃描**（僅評估已變更的技能）和**完整盤點**（全面審查所有技能）。

## 設計理念

- 評估基於 AI 整體判斷，而非數字評分
- 裁決分類：保留（Keep）、改進（Improve）、更新（Update）、退役（Retire）、合併（Merge）
- 評估以清單為依據，不依技能來源（ECC、自行撰寫、自動擷取）而有所差異
- 歸檔/刪除操作始終需要使用者明確確認

## 使用情境

- 定期技能品質審查
- 安裝新技能後評估整體品質
- 發現技能過時或重複內容時
- 維護 Claude Code 設定的整體健康狀態

## 使用範例

### 操作模式

| 模式 | 觸發條件 | 預計時間 |
|------|---------|---------|
| 快速掃描 | `results.json` 存在（預設）| 5-10 分鐘 |
| 完整盤點 | `results.json` 不存在，或 `/skill-stocktake full` | 20-30 分鐘 |

### 執行指令

```bash
# 執行技能盤點（從任何位置）
/skill-stocktake

# 完整盤點
/skill-stocktake full

# 從特定專案目錄執行（包含專案層級技能）
cd ~/path/to/my-project
/skill-stocktake
```

### 裁決標準

| 裁決 | 含義 |
|------|------|
| Keep | 有用且最新 |
| Improve | 值得保留，但有具體改善建議 |
| Update | 參考的技術已過時（透過 WebSearch 驗證）|
| Retire | 品質低劣、過時，或成本不對稱 |
| Merge into [X] | 與另一個技能有大量重疊，指名合併目標 |

### 評估清單

```
- [ ] 已檢查與其他技能的內容重疊
- [ ] 已檢查與 MEMORY.md / CLAUDE.md 的重疊
- [ ] 已驗證技術參考的新鮮度
- [ ] 已考量使用頻率
```

### 整體判斷維度

- **可行動性**：含程式碼範例、指令或步驟，讓你能立即行動
- **範疇適合性**：名稱、觸發條件和內容一致；不過寬或過窄
- **獨特性**：價值無法被 MEMORY.md / CLAUDE.md / 其他技能取代
- **時效性**：技術參考在當前環境中有效

### 結果快取檔案

`~/.claude/skills/skill-stocktake/results.json` 儲存評估結果，格式如下：

```json
{
  "evaluated_at": "2026-05-11T10:00:00Z",
  "mode": "full",
  "skills": {
    "skill-name": {
      "verdict": "Keep",
      "reason": "具體、可行動、對 X 工作流程有獨特價值",
      "mtime": "2026-01-15T08:30:00Z"
    }
  }
}
```
