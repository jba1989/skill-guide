# Claude Code Skill 使用指南

> 本文件為所有已安裝 Skills 的中文參考索引。
> 共 **316 個文件**，涵蓋 **13 個類別**。

---

## 目錄

- [自訂技能 (custom)](#自訂技能)
- [Superpowers](#superpowers)
- [Zeabur 部署](#zeabur)
- [Cloudflare](#cloudflare)
- [SearchFit SEO](#searchfit-seo)
- [Chrome DevTools](#chrome-devtools)
- [Supabase](#supabase)
- [Stripe](#stripe)
- [Data Engineering (Astronomer/Airflow)](#data-engineering)
- [前端設計 (frontend)](#前端設計)
- [Hookify](#hookify)
- [Everything Claude Code](#everything-claude-code)
- [其他工具 (misc)](#其他工具)

---

## 自訂技能

> 路徑：`custom/` | 來源：本地安裝 (`~/.claude/skills/`)

| 技能 | 用途 |
|------|------|
| [app-image-designer](custom/app-image-designer.md) | 透過 Gemini CLI + Nano Banana API 生成 App 圖片素材 |
| [find-skills](custom/find-skills.md) | 搜尋並安裝 Agent Skills 生態系統中的技能 |
| [ghost-blog-publisher](custom/ghost-blog-publisher.md) | 自動化 Ghost CMS 文章發布（含封面圖） |
| [ghost-manager](custom/ghost-manager.md) | 程式化管理 Ghost CMS（CRUD、Tags、Members）|
| [tradinglab-stack](custom/tradinglab-stack.md) | TradingLabNet Docker 容器跨層操作 |
| [tradinglab-threads-post](custom/tradinglab-threads-post.md) | 生成 TradingLabNet Threads 貼文與影片腳本 |

---

## Superpowers

> 路徑：`superpowers/` | 呼叫：`/superpowers:{skill-name}`

| 技能 | 用途 |
|------|------|
| [brainstorming](superpowers/brainstorming.md) | 創意工作前的設計對話，先設計後實作 |
| [dispatching-parallel-agents](superpowers/dispatching-parallel-agents.md) | 同時派發多個獨立 agent 並行處理 |
| [executing-plans](superpowers/executing-plans.md) | 在同一 session 中執行計畫 |
| [finishing-a-development-branch](superpowers/finishing-a-development-branch.md) | 完成開發分支的整合流程 |
| [receiving-code-review](superpowers/receiving-code-review.md) | 技術性評估審查意見 |
| [requesting-code-review](superpowers/requesting-code-review.md) | 派發 subagent 進行程式碼審查 |
| [subagent-driven-development](superpowers/subagent-driven-development.md) | 每個任務用全新 subagent 執行 |
| [systematic-debugging](superpowers/systematic-debugging.md) | 找根本原因再修復，避免猜測 |
| [test-driven-development](superpowers/test-driven-development.md) | TDD 鐵律：先測試後實作 |
| [using-git-worktrees](superpowers/using-git-worktrees.md) | 建立隔離工作區保護主分支 |
| [using-superpowers](superpowers/using-superpowers.md) | 框架入口，定義 skill 使用規則 |
| [verification-before-completion](superpowers/verification-before-completion.md) | 執行指令後才能宣稱完成 |
| [writing-plans](superpowers/writing-plans.md) | 將設計轉化為細粒度實作計畫 |
| [writing-skills](superpowers/writing-skills.md) | 用 TDD 方法建立新 skill 文件 |

---

## Zeabur

> 路徑：`zeabur/` | 呼叫：`/zeabur:{skill-name}`

| 技能 | 用途 |
|------|------|
| [zeabur-ai-hub](zeabur/zeabur-ai-hub.md) | AI Hub API 管理與 LLM 服務 |
| [zeabur-deploy](zeabur/zeabur-deploy.md) | 部署本地專案（直接或 Git 部署）|
| [zeabur-deployment-logs](zeabur/zeabur-deployment-logs.md) | 查看執行時期與建置日誌 |
| [zeabur-domain-dns](zeabur/zeabur-domain-dns.md) | DNS 記錄管理 |
| [zeabur-domain-register](zeabur/zeabur-domain-register.md) | 網域購買與 WHOIS 管理 |
| [zeabur-domain-url](zeabur/zeabur-domain-url.md) | 公開網域與 URL 設定 |
| [zeabur-email](zeabur/zeabur-email.md) | ZSend 電子郵件服務管理 |
| [zeabur-migration](zeabur/zeabur-migration.md) | 資料庫 Migration 問題修復 |
| [zeabur-port-mismatch](zeabur/zeabur-port-mismatch.md) | Port 不匹配、502 問題診斷 |
| [zeabur-project-create](zeabur/zeabur-project-create.md) | 建立新專案 |
| [zeabur-project-delete](zeabur/zeabur-project-delete.md) | 安全刪除專案 |
| [zeabur-restart](zeabur/zeabur-restart.md) | 重啟服務 |
| [zeabur-server-catalog](zeabur/zeabur-server-catalog.md) | 可租用伺服器型號目錄 |
| [zeabur-server-list](zeabur/zeabur-server-list.md) | 列出已租用伺服器 |
| [zeabur-server-rent](zeabur/zeabur-server-rent.md) | 租用新專用伺服器 |
| [zeabur-service-delete](zeabur/zeabur-service-delete.md) | 安全刪除服務 |
| [zeabur-service-exec](zeabur/zeabur-service-exec.md) | 在容器內執行指令 |
| [zeabur-service-list](zeabur/zeabur-service-list.md) | 列出服務並取得 ID |
| [zeabur-startup-order](zeabur/zeabur-startup-order.md) | 服務啟動順序問題修復 |
| [zeabur-template](zeabur/zeabur-template.md) | Template YAML 建立與除錯 |
| [zeabur-template-backup](zeabur/zeabur-template-backup.md) | 線上 Template 下載備份 |
| [zeabur-template-deploy](zeabur/zeabur-template-deploy.md) | 部署 Template 至專案 |
| [zeabur-template-publish](zeabur/zeabur-template-publish.md) | 發布 Template 至 Marketplace |
| [zeabur-update-service](zeabur/zeabur-update-service.md) | 不重新部署只更新環境變數 |
| [zeabur-variables](zeabur/zeabur-variables.md) | 環境變數管理 |

---

## Cloudflare

> 路徑：`cloudflare/` | 呼叫：`/cloudflare:{skill-name}`

| 技能 | 用途 |
|------|------|
| [agents-sdk](cloudflare/agents-sdk.md) | Agents SDK API（callable RPC、排程、Workflow）|
| [building-ai-agent-on-cloudflare](cloudflare/building-ai-agent-on-cloudflare.md) | 在 Cloudflare 建構 AI Agent |
| [building-mcp-server-on-cloudflare](cloudflare/building-mcp-server-on-cloudflare.md) | 在 Workers 上建構遠端 MCP 伺服器 |
| [cloudflare](cloudflare/cloudflare.md) | 平台全覽與產品選擇決策樹 |
| [durable-objects](cloudflare/durable-objects.md) | 有狀態邊緣計算（SQLite、RPC、Alarm）|
| [sandbox-sdk](cloudflare/sandbox-sdk.md) | 安全隔離程式碼執行環境 |
| [web-perf](cloudflare/web-perf.md) | Chrome DevTools 效能稽核 + Core Web Vitals |
| [workers-best-practices](cloudflare/workers-best-practices.md) | Workers 生產最佳實踐（14 種反模式）|
| [wrangler](cloudflare/wrangler.md) | Wrangler CLI 完整指南 |

---

## SearchFit SEO

> 路徑：`searchfit-seo/` | 呼叫：`/searchfit-seo:{skill-name}`

| 技能 | 用途 |
|------|------|
| [ai-visibility](searchfit-seo/ai-visibility.md) | 評估品牌在 ChatGPT/Claude/Gemini 的曝光 |
| [broken-links](searchfit-seo/broken-links.md) | 掃描內外部失效連結 |
| [content-brief](searchfit-seo/content-brief.md) | 生成可交給寫手的文章藍圖 |
| [content-strategy](searchfit-seo/content-strategy.md) | 主題權威地圖與 12 週發布日曆 |
| [content-translation](searchfit-seo/content-translation.md) | 多語言本地化翻譯 + hreflang |
| [internal-linking](searchfit-seo/internal-linking.md) | Hub & Spoke 內部連結策略 |
| [keyword-clustering](searchfit-seo/keyword-clustering.md) | 關鍵字分群避免蠶食 |
| [on-page-seo](searchfit-seo/on-page-seo.md) | 逐頁診斷 Title/Meta/H1 |
| [schema-markup](searchfit-seo/schema-markup.md) | 生成 JSON-LD 結構化資料 |
| [seo-audit](searchfit-seo/seo-audit.md) | 8 大面向全站 SEO 稽核 |
| [technical-seo](searchfit-seo/technical-seo.md) | Core Web Vitals、robots.txt、sitemap 診斷 |

---

## Chrome DevTools

> 路徑：`chrome-devtools/` | 呼叫：`/chrome-devtools-mcp:{skill-name}`

| 技能 | 用途 |
|------|------|
| [a11y-debugging](chrome-devtools/a11y-debugging.md) | 無障礙除錯（Lighthouse、焦點、色彩對比）|
| [chrome-devtools](chrome-devtools/chrome-devtools.md) | Chrome DevTools 核心操作指引 |
| [chrome-devtools-cli](chrome-devtools/chrome-devtools-cli.md) | CLI 命令完整參考 |
| [debug-optimize-lcp](chrome-devtools/debug-optimize-lcp.md) | LCP 四大子部分分析與優化 |
| [memory-leak-debugging](chrome-devtools/memory-leak-debugging.md) | 記憶體洩漏偵測（memlab）|
| [troubleshooting](chrome-devtools/troubleshooting.md) | 六步驟系統化排解流程 |

---

## Supabase

> 路徑：`supabase/` | 呼叫：`/supabase:{skill-name}`

| 技能 | 用途 |
|------|------|
| [supabase](supabase/supabase.md) | 完整 Supabase 整合指南 |
| [supabase-postgres-best-practices](supabase/supabase-postgres-best-practices.md) | 8 大類 Postgres 規則（索引、RLS、連線池）|

---

## Stripe

> 路徑：`stripe/` | 呼叫：`/stripe:{skill-name}`

| 技能 | 用途 |
|------|------|
| [explain-error](stripe/explain-error.md) | Stripe 錯誤代碼解說 |
| [stripe-best-practices](stripe/stripe-best-practices.md) | 整合路由決策表 + Webhook 安全 |
| [stripe-projects](stripe/stripe-projects.md) | Stripe Projects CLI 初始化 |
| [test-cards](stripe/test-cards.md) | 測試卡號速查表 |
| [upgrade-stripe](stripe/upgrade-stripe.md) | SDK 升級步驟與版本對應表 |

---

## Data Engineering

> 路徑：`data-engineering/` | 呼叫：`/astronomer-data:{skill-name}`
> 涵蓋 Apache Airflow、dbt、Astronomer 平台

| 技能 | 用途 |
|------|------|
| [airflow](data-engineering/airflow.md) | af CLI 操作總覽 |
| [airflow-hitl](data-engineering/airflow-hitl.md) | 人工介入工作流程 |
| [airflow-plugins](data-engineering/airflow-plugins.md) | Airflow 3 外掛系統 |
| [analyzing-data](data-engineering/analyzing-data.md) | 資料倉儲查詢和智慧快取 |
| [annotating-task-lineage](data-engineering/annotating-task-lineage.md) | 手動血緣標注 |
| [authoring-dags](data-engineering/authoring-dags.md) | DAG 撰寫最佳實踐 |
| [blueprint](data-engineering/blueprint.md) | YAML 驅動的 DAG 組合系統 |
| [checking-freshness](data-engineering/checking-freshness.md) | 資料新鮮度快速檢查 |
| [cosmos-dbt-core](data-engineering/cosmos-dbt-core.md) | Cosmos + dbt Core 整合 |
| [cosmos-dbt-fusion](data-engineering/cosmos-dbt-fusion.md) | Cosmos + dbt Fusion 整合 |
| [creating-openlineage-extractors](data-engineering/creating-openlineage-extractors.md) | 自訂 OpenLineage 擷取器 |
| [debugging-dags](data-engineering/debugging-dags.md) | DAG 失敗系統性診斷 |
| [deploying-airflow](data-engineering/deploying-airflow.md) | Astro / Docker Compose / K8s 部署 |
| [managing-astro-deployments](data-engineering/managing-astro-deployments.md) | 管理 Astro 生產部署 |
| [managing-astro-local-env](data-engineering/managing-astro-local-env.md) | 本地環境管理 |
| [migrating-airflow-2-to-3](data-engineering/migrating-airflow-2-to-3.md) | Airflow 2→3 遷移指引 |
| [profiling-tables](data-engineering/profiling-tables.md) | 資料表深度剖析 |
| [setting-up-astro-project](data-engineering/setting-up-astro-project.md) | 初始化 Astro 專案 |
| [testing-dags](data-engineering/testing-dags.md) | DAG 測試迭代循環 |
| [tracing-downstream-lineage](data-engineering/tracing-downstream-lineage.md) | 下游血緣影響分析 |
| [tracing-upstream-lineage](data-engineering/tracing-upstream-lineage.md) | 上游血緣追蹤 |
| [warehouse-init](data-engineering/warehouse-init.md) | 初始化倉儲結構探索 |

---

## 前端設計

> 路徑：`frontend/`

| 技能 | 用途 |
|------|------|
| [frontend-design](frontend/frontend-design.md) | 建立生產級前端介面 |

---

## Hookify

> 路徑：`hookify/` | 用於管理 Claude Code hooks（自動化行為規則）

| 技能 | 用途 |
|------|------|
| [hookify](hookify/hookify.md) | 核心指令，從對話自動建立規則 |
| [hookify-configure](hookify/hookify-configure.md) | 互動式啟用/停用規則 |
| [hookify-help](hookify/hookify-help.md) | Hookify 使用說明 |
| [hookify-list](hookify/hookify-list.md) | 列出所有已設定的 hook 規則 |
| [writing-rules](hookify/writing-rules.md) | Hook 規則撰寫語法指引 |

---

## Everything Claude Code

> 路徑：`everything-cc/` | 呼叫：`/everything-claude-code:{skill-name}`
> 共 **179 個文件**，包含 Skills（知識型）和 Commands（指令型）

### ECC Commands（以 `cmd-` 開頭）

| 指令 | 用途 |
|------|------|
| [cmd-aside](everything-cc/cmd-aside.md) | 任務中插入側邊問答 |
| [cmd-build-fix](everything-cc/cmd-build-fix.md) | 自動偵測建置系統並修復錯誤 |
| [cmd-checkpoint](everything-cc/cmd-checkpoint.md) | 建立/驗證開發工作流程的檢查點 |
| [cmd-claw](everything-cc/cmd-claw.md) | 啟動 NanoClaw 持久化 REPL |
| [cmd-code-review](everything-cc/cmd-code-review.md) | 安全性與程式碼品質審查 |
| [cmd-context-budget](everything-cc/cmd-context-budget.md) | 分析 context 使用量並優化 |
| [cmd-cpp-build](everything-cc/cmd-cpp-build.md) | C++ 建置錯誤修復 |
| [cmd-cpp-review](everything-cc/cmd-cpp-review.md) | C++ 程式碼全面審查 |
| [cmd-cpp-test](everything-cc/cmd-cpp-test.md) | C++ TDD（GoogleTest）|
| [cmd-devfleet](everything-cc/cmd-devfleet.md) | 多 agent 平行協調執行 |
| [cmd-docs](everything-cc/cmd-docs.md) | 透過 Context7 查詢最新文件 |
| [cmd-e2e](everything-cc/cmd-e2e.md) | Playwright E2E 測試生成與執行 |
| [cmd-eval](everything-cc/cmd-eval.md) | 評估驅動開發工作流程 |
| [cmd-evolve](everything-cc/cmd-evolve.md) | 分析 instincts 並演化成工具 |
| [cmd-go-build](everything-cc/cmd-go-build.md) | Go 建置錯誤修復 |
| [cmd-go-review](everything-cc/cmd-go-review.md) | Go 程式碼全面審查 |
| [cmd-go-test](everything-cc/cmd-go-test.md) | Go TDD（表格驅動測試）|
| [cmd-gradle-build](everything-cc/cmd-gradle-build.md) | Gradle/Android 建置錯誤修復 |
| [cmd-harness-audit](everything-cc/cmd-harness-audit.md) | Harness 品質審計評分 |
| [cmd-instinct-export](everything-cc/cmd-instinct-export.md) | 匯出 instincts 為 YAML |
| [cmd-instinct-import](everything-cc/cmd-instinct-import.md) | 從檔案或 URL 匯入 instincts |
| [cmd-instinct-status](everything-cc/cmd-instinct-status.md) | 顯示已學習 instincts 狀態 |
| [cmd-kotlin-build](everything-cc/cmd-kotlin-build.md) | Kotlin/Gradle 建置錯誤修復 |
| [cmd-kotlin-review](everything-cc/cmd-kotlin-review.md) | Kotlin 程式碼全面審查 |
| [cmd-kotlin-test](everything-cc/cmd-kotlin-test.md) | Kotlin TDD（Kotest）|
| [cmd-learn](everything-cc/cmd-learn.md) | 從對話萃取可重用模式 |
| [cmd-learn-eval](everything-cc/cmd-learn-eval.md) | 帶品質評估的模式萃取 |
| [cmd-loop-start](everything-cc/cmd-loop-start.md) | 啟動自主循環流程 |
| [cmd-loop-status](everything-cc/cmd-loop-status.md) | 監控自主循環狀態 |
| [cmd-model-route](everything-cc/cmd-model-route.md) | 動態模型路由 |
| [cmd-multi-backend](everything-cc/cmd-multi-backend.md) | 多模型後端協作 |
| [cmd-multi-execute](everything-cc/cmd-multi-execute.md) | 多 agent 並行執行 |
| [cmd-multi-frontend](everything-cc/cmd-multi-frontend.md) | 多模型前端協作 |
| [cmd-multi-plan](everything-cc/cmd-multi-plan.md) | 多 agent 並行規劃 |
| [cmd-multi-workflow](everything-cc/cmd-multi-workflow.md) | 多模型工作流程 |
| [cmd-orchestrate](everything-cc/cmd-orchestrate.md) | 複雜任務的 agent 協調 |
| [cmd-plan](everything-cc/cmd-plan.md) | 實作計畫生成 |
| [cmd-pm2](everything-cc/cmd-pm2.md) | PM2 服務管理 |
| [cmd-projects](everything-cc/cmd-projects.md) | 多專案管理 |
| [cmd-promote](everything-cc/cmd-promote.md) | 升級 instincts 為正式工具 |
| [cmd-prompt-optimize](everything-cc/cmd-prompt-optimize.md) | Prompt 品質優化 |
| [cmd-prune](everything-cc/cmd-prune.md) | 清理過時 instincts |
| [cmd-python-review](everything-cc/cmd-python-review.md) | Python 程式碼全面審查 |
| [cmd-quality-gate](everything-cc/cmd-quality-gate.md) | 品質關卡驗證 |
| [cmd-refactor-clean](everything-cc/cmd-refactor-clean.md) | 程式碼重構清理 |
| [cmd-resume-session](everything-cc/cmd-resume-session.md) | 恢復上一個 session |
| [cmd-rules-distill](everything-cc/cmd-rules-distill.md) | 從對話萃取規則 |
| [cmd-rust-build](everything-cc/cmd-rust-build.md) | Rust 建置錯誤修復 |
| [cmd-rust-review](everything-cc/cmd-rust-review.md) | Rust 程式碼全面審查 |
| [cmd-rust-test](everything-cc/cmd-rust-test.md) | Rust TDD |
| [cmd-save-session](everything-cc/cmd-save-session.md) | 儲存當前 session |
| [cmd-sessions](everything-cc/cmd-sessions.md) | Session 管理 |
| [cmd-setup-pm](everything-cc/cmd-setup-pm.md) | 初始化 PM 工作流程 |
| [cmd-skill-create](everything-cc/cmd-skill-create.md) | 建立新 skill |
| [cmd-skill-health](everything-cc/cmd-skill-health.md) | 診斷 skill 健康狀態 |
| [cmd-tdd](everything-cc/cmd-tdd.md) | TDD 工作流程指引 |
| [cmd-test-coverage](everything-cc/cmd-test-coverage.md) | 測試覆蓋率分析 |
| [cmd-update-codemaps](everything-cc/cmd-update-codemaps.md) | 更新程式碼地圖 |
| [cmd-update-docs](everything-cc/cmd-update-docs.md) | 更新文件 |
| [cmd-verify](everything-cc/cmd-verify.md) | 驗證工作完成狀態 |

### ECC Skills（知識型，詳見 `everything-cc/` 目錄）

依類別分組：

**AI / Agent 工程**
`agent-eval` · `agent-harness-construction` · `agentic-engineering` · `ai-first-engineering` · `ai-regression-testing` · `autonomous-loops` · `continuous-agent-loop` · `cost-aware-llm-pipeline` · `eval-harness` · `foundation-models-on-device` · `regex-vs-llm-structured-text`

**架構 / 設計模式**
`api-design` · `architecture-decision-records` · `backend-patterns` · `blueprint` · `coding-standards` · `codebase-onboarding` · `configure-ecc` · `deployment-patterns` · `docker-patterns` · `search-first`

**前端 / UI**
`frontend-patterns` · `frontend-slides` · `liquid-glass-design` · `nextjs-turbopack` · `nuxt4-patterns`

**語言：Go**
`golang-patterns` · `golang-testing`

**語言：Python**
`python-patterns` · `python-testing` · `pytorch-patterns` · `django-patterns` · `django-security` · `django-tdd` · `django-verification`

**語言：Kotlin / Android**
`android-clean-architecture` · `compose-multiplatform-patterns` · `kotlin-coroutines-flows` · `kotlin-exposed-patterns` · `kotlin-ktor-patterns` · `kotlin-patterns` · `kotlin-testing`

**語言：Java / Spring Boot**
`java-coding-standards` · `jpa-patterns` · `springboot-patterns` · `springboot-security` · `springboot-tdd` · `springboot-verification`

**語言：Swift / iOS**
`swift-actor-persistence` · `swift-concurrency-6-2` · `swift-protocol-di-testing` · `swiftui-patterns`

**語言：Rust**
`rust-patterns` · `rust-testing`

**語言：Laravel / PHP**
`laravel-patterns` · `laravel-security` · `laravel-tdd` · `laravel-verification`

**語言：C++**
`cpp-coding-standards` · `cpp-testing`

**語言：Perl**
`perl-patterns` · `perl-security` · `perl-testing`

**語言：Flutter / Dart**
`flutter-dart-code-review`

**資料庫**
`clickhouse-io` · `database-migrations` · `postgres-patterns`

**安全**
`security-review` · `security-scan`

**測試**
`e2e-testing` · `tdd-workflow` · `verification-loop`

**Claude / LLM 開發**
`claude-api` · `claude-devfleet` · `content-hash-cache-pattern` · `context-budget` · `deep-research` · `documentation-lookup` · `iterative-retrieval` · `mcp-server-patterns` · `nanoclaw-repl` · `prompt-optimizer`

**Skill / ECC 管理**
`configure-ecc` · `skill-comply` · `skill-stocktake` · `rules-distill` · `continuous-learning` · `continuous-learning-v2`

**內容 / 媒體**
`article-writing` · `content-engine` · `crosspost` · `fal-ai-media` · `video-editing` · `videodb`

**商業 / 產業**
`carrier-relationship-management` · `customs-trade-compliance` · `energy-procurement` · `enterprise-agent-ops` · `inventory-demand-planning` · `investor-materials` · `investor-outreach` · `logistics-exception-management` · `market-research` · `production-scheduling` · `quality-nonconformance` · `returns-reverse-logistics` · `strategic-compact`

**其他工具**
`bun-runtime` · `click-path-audit` · `dmux-workflows` · `exa-search` · `nutrient-document-processing` · `project-guidelines-example` · `ralphinho-rfc-pipeline` · `santa-method` · `team-builder` · `visa-doc-translate` · `x-api`

---

## 其他工具

> 路徑：`misc/` | 各類 Plugin 和內建工具

### 內建 Skills
| 技能 | 用途 |
|------|------|
| [init](misc/init.md) | 初始化 CLAUDE.md 文件 |
| [fewer-permission-prompts](misc/fewer-permission-prompts.md) | 減少權限提示 allowlist |
| [keybindings-help](misc/keybindings-help.md) | 自訂鍵盤快捷鍵 |
| [loop](misc/loop.md) | 週期性執行指令 |
| [review](misc/review.md) | 程式碼規範審查 |
| [schedule](misc/schedule.md) | Cron 排程遠端 agent |
| [security-review](misc/security-review.md) | 安全弱點偵測（OWASP）|
| [simplify](misc/simplify.md) | 程式碼品質審查與修復 |
| [update-config](misc/update-config.md) | 設定 settings.json / hooks |

### Commit Commands
| 技能 | 用途 |
|------|------|
| [commit](misc/commit.md) | 建立 Git commit |
| [commit-push-pr](misc/commit-push-pr.md) | 一鍵 commit + push + 開 PR |
| [clean-gone](misc/clean-gone.md) | 清理 [gone] 分支 |

### PR Review Toolkit
| 技能 | 用途 |
|------|------|
| [review-pr](misc/review-pr.md) | 多 Agent 全面 PR 審查 |
| [pr-code-reviewer](misc/pr-code-reviewer.md) | 程式碼規範與 Bug 審查 |
| [pr-silent-failure-hunter](misc/pr-silent-failure-hunter.md) | 靜默錯誤偵測 |
| [pr-code-simplifier](misc/pr-code-simplifier.md) | 程式碼簡化 |
| [pr-comment-analyzer](misc/pr-comment-analyzer.md) | 程式碼註解品質分析 |
| [pr-test-analyzer](misc/pr-test-analyzer.md) | 測試覆蓋率分析 |
| [pr-type-design-analyzer](misc/pr-type-design-analyzer.md) | 型別設計評分 |

### Ralph Loop
| 技能 | 用途 |
|------|------|
| [ralph-loop](misc/ralph-loop.md) | 啟動 Ralph Loop 迭代循環 |
| [ralph-cancel](misc/ralph-cancel.md) | 取消活躍的 Ralph Loop |
| [ralph-help](misc/ralph-help.md) | Ralph Loop 說明 |

### Agent SDK Dev
| 技能 | 用途 |
|------|------|
| [agent-sdk-new-app](misc/agent-sdk-new-app.md) | 建立新 Agent SDK 應用程式 |
| [agent-sdk-verifier-ts](misc/agent-sdk-verifier-ts.md) | TypeScript SDK 設定驗證 |
| [agent-sdk-verifier-py](misc/agent-sdk-verifier-py.md) | Python SDK 設定驗證 |

### Claude 管理工具
| 技能 | 用途 |
|------|------|
| [claude-automation-recommender](misc/claude-automation-recommender.md) | 推薦最適合的 Claude Code 自動化配置 |
| [claude-md-improver](misc/claude-md-improver.md) | 審計並改進 CLAUDE.md 品質 |
| [revise-claude-md](misc/revise-claude-md.md) | 工作階段結束後快速記錄學習 |
| [skill-creator](misc/skill-creator.md) | 建立、測試和優化 skill |
| [code-review](misc/code-review.md) | 多 Agent 平行 PR 審查 |
| [playground](misc/playground.md) | 互動式 HTML Playground |

---

*由 Claude Code 自動生成 · 2026-05-11*
