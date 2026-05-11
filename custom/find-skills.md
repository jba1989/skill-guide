# 尋找與安裝技能

> **Plugin 來源：** 自訂技能（本地安裝）
> **呼叫方式：** `/find-skills`

## 描述功能

這個 skill 幫助使用者從開放的 Agent Skills 生態系統中搜尋並安裝合適的技能（skill）。透過 `npx skills` CLI 工具，可以用關鍵字搜尋技能、查看安裝指令、以及直接安裝技能到全局或專案層級。所有可用技能都可在 https://skills.sh/ 上瀏覽。

## 設計理念

這個 skill 的設計理念是讓 Claude Code 的能力可以被模組化擴展。當使用者詢問「有沒有辦法做 X」或「有什麼工具可以幫忙 Y」時，不應該假設功能不存在或立刻手動實作，而是先在技能生態系統中搜尋，看看是否已有成熟的解決方案可以安裝使用。這樣可以避免重複造輪子，並確保使用社群驗證過的最佳實踐。

## 使用情境

- 詢問「有沒有辦法做 X？」，X 可能對應某個現有技能時
- 說「幫我找一個 X 的 skill」或「有沒有 X 功能的技能？」時
- 詢問某項專業領域的能力（如 React 效能優化、PR Review、文件生成等）時
- 想要擴展 Claude Code 的能力，但不確定有哪些現成技能可用時
- 想要找某個特定框架或工具的最佳實踐 skill 時

## 使用範例

**範例 1：搜尋特定領域技能**
```
/find-skills 幫我找 React 效能優化相關的 skill
```
skill 執行：
```bash
npx skills find react performance
```
找到後回報安裝指令，例如：
```
npx skills add vercel-labs/agent-skills@vercel-react-best-practices
```

**範例 2：搜尋 PR Review 技能**
```
/find-skills 有沒有可以幫我做 Code Review 的 skill？
```
skill 執行：
```bash
npx skills find pr review
```

**範例 3：直接安裝技能**
```
/find-skills 幫我安裝 changelog 生成技能
```
skill 搜尋後，若使用者同意，執行全局安裝：
```bash
npx skills add <owner/repo@skill> -g -y
```

**常見搜尋分類：**

| 分類 | 搜尋關鍵字範例 |
|------|--------------|
| 前端開發 | `react`, `nextjs`, `typescript`, `tailwind` |
| 測試 | `testing`, `jest`, `playwright`, `e2e` |
| DevOps | `deploy`, `docker`, `kubernetes`, `ci-cd` |
| 文件 | `docs`, `readme`, `changelog` |
| 程式碼品質 | `review`, `lint`, `refactor` |

## 注意事項

- 需要已安裝 Node.js 才能使用 `npx skills` 指令
- 技能安裝時加 `-g` 旗標為全局安裝（`~/.claude/skills/`），不加則安裝至當前專案
- 加 `-y` 旗標可跳過安裝確認提示
- 若搜尋不到相關技能，skill 會直接協助完成任務，並建議可用 `npx skills init my-skill-name` 建立自訂技能
- 更多技能資源：https://skills.sh/，常見來源包含 `vercel-labs/agent-skills` 與 `ComposioHQ/awesome-claude-skills`
