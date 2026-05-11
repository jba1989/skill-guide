# Data Scraper Agent

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:data-scraper-agent`

## 描述功能

建立任何公開資料來源的全自動 AI 驅動資料收集 Agent。支援排程執行、以免費 LLM（Gemini Flash）豐富資料、儲存至 Notion/Sheets/Supabase，並能從使用者回饋中學習改進。100% 免費運行於 GitHub Actions。

## 設計理念

每個資料爬取 Agent 由三層組成：
- **COLLECT**（爬取）：排程執行的爬蟲
- **ENRICH**（豐富）：AI 評分、摘要與分類
- **STORE**（儲存）：結果存入資料庫供查閱

善用免費工具組合（Gemini Flash + GitHub Actions + Notion）實現零成本自動化，並透過批次 API 呼叫避免免費額度耗盡。

## 使用情境

- 使用者想爬取或監控任何公開網站或 API
- 使用者說「build a bot that checks...」、「monitor X for me」、「collect data from...」
- 追蹤職缺、價格、新聞、GitHub repo、體育賽果、活動清單
- 詢問如何不付費主機實現資料收集自動化
- 想要能從使用者決策中自動改進的 Agent

## 使用範例

### 免費工具組合

| 層次 | 工具 | 原因 |
|------|------|------|
| 爬取 | `requests` + `BeautifulSoup` | 免費，涵蓋 80% 公開網站 |
| JS 渲染頁面 | `playwright`（免費） | 一般 HTML 爬取失敗時使用 |
| AI 豐富 | Gemini Flash REST API | 每天 500 次請求、1M tokens — 免費 |
| 儲存 | Notion API | 免費方案，審查介面佳 |
| 排程 | GitHub Actions cron | 公開 repo 免費 |
| 學習 | JSON 回饋檔案於 repo | 零基礎設施，git 持久化 |

### AI 批次呼叫（避免速率限制）

```python
# 不好：33 個項目呼叫 33 次 API
for item in items:
    result = call_ai(item)  # 33 次呼叫 → 觸達速率限制

# 好：33 個項目只呼叫 7 次 API（批次大小 5）
for batch in chunks(items, size=5):
    results = call_ai(batch)  # 7 次呼叫 → 維持在免費額度內
```

### Gemini AI 客戶端（自動備援）

```python
MODEL_FALLBACK = [
    "gemini-2.0-flash-lite",
    "gemini-2.0-flash",
    "gemini-2.5-flash",
    "gemini-flash-lite-latest",
]
```

### GitHub Actions 排程

```yaml
name: Data Scraper Agent
on:
  schedule:
    - cron: "0 */3 * * *"  # 每 3 小時執行
  workflow_dispatch:         # 允許手動觸發
```

### 常見使用情境

- 職缺看板 → 依履歷評估相關性
- 產品價格 → 降價時發出提醒
- GitHub repo → 摘要新版本發布
- 新聞 feed → 依主題與情緒分類
- 體育賽果 → 擷取統計至追蹤器
- 活動行事曆 → 依興趣過濾

### 完成前品質檢查清單

- [ ] `config.yaml` 控制所有使用者設定，無硬編碼值
- [ ] `profile/context.md` 包含使用者特定的 AI 比對情境
- [ ] 每次儲存前依 URL 去重
- [ ] Gemini 客戶端有備援鏈（4 個模型）
- [ ] 批次大小 ≤ 5 個項目每次 API 呼叫
- [ ] `.env` 列入 `.gitignore`
- [ ] GitHub Actions 每次執行後提交 `feedback.json`
