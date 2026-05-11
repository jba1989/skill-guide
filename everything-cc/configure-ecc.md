# Configure ECC

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:configure-ecc`

## 描述功能

Everything Claude Code（ECC）的互動式安裝精靈。透過逐步引導協助使用者選擇並安裝 skills 和 rules 到使用者層級或專案層級的目錄，驗證安裝路徑，並可選擇性地最佳化已安裝的檔案。可作為整個 ECC 生態系的設定入口點。

## 設計理念

安裝精靈採用六步驟流程：
1. **克隆 ECC repository**（從 GitHub 到 `/tmp`）
2. **選擇安裝層級**（使用者層級 `~/.claude/` 或專案層級 `.claude/`）
3. **選擇並安裝 Skills**（核心套件 vs 利基框架包，按類別選擇）
4. **選擇並安裝 Rules**（通用規則 + 語言特定規則）
5. **安裝後驗證**（檔案存在性、路徑參考、跨 skill 依賴）
6. **可選最佳化**（依專案技術堆疊調整已安裝檔案）

核心原則：只修改安裝目標（`$TARGET/`），絕不修改 ECC 來源 repository。

## 使用情境

- 使用者說「configure ecc」、「install ecc」、「setup everything claude code」
- 想要選擇性安裝 ECC 中的 skills 或 rules
- 想要驗證或修復現有的 ECC 安裝
- 想要針對自己的專案最佳化已安裝的 skills 或 rules

## 使用範例

**安裝核心 Skills 套件包括：**
- 工程、評估（evals）、驗證、安全、前端設計
- Anthropic 跨功能 skills（article-writing、content-engine、market-research）

**7 個可選的 Skill 類別：**

| 類別 | 主要 Skills |
|------|------------|
| 框架與語言 | Django、Laravel、Spring Boot、Go、Python、Java、Frontend、Backend patterns |
| 資料庫 | PostgreSQL、ClickHouse、JPA/Hibernate |
| 工作流與品質 | TDD、驗證、學習、安全審查 |
| 研究與 APIs | Deep research、Exa search、Claude API |
| 社群與內容分發 | X/Twitter API、跨平台發布 |
| 媒體生成 | fal.ai 圖片/影片/音訊、VideoDB |
| 協調（Orchestration） | dmux 多代理工作流 |

**4 個規則集：**
- `common`（推薦，語言無關原則，8 個檔案）
- `typescript`（TS/JS 模式、hooks、Playwright 測試）
- `python`（Python 模式、pytest、black/ruff 格式化）
- `golang`（Go 模式、表格驅動測試、gofmt/staticcheck）

**安裝驗證檢查：**
- 驗證檔案存在於目標位置
- 掃描路徑參考（`~/.claude/`、`../common/`）
- 檢查跨 skill 依賴（如 `django-tdd` 需要 `django-patterns`）

**常見問題：**
- Skills 未被 Claude Code 辨識：確認目錄中有 `SKILL.md`（不是散落的 .md 檔案）
- Rules 未生效：確認是平面檔案結構，如 `$TARGET/rules/coding-style.md`（不是 `rules/common/coding-style.md`）
- 安裝後重啟 Claude Code
