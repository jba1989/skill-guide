# /pm2 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/pm2`

## 描述功能

自動分析專案結構，偵測所有服務（前端/後端/資料庫），並生成完整的 PM2 設定檔與 Claude 快速指令檔案。執行後可用 `/pm2-all`、`/pm2-{port}` 等簡短指令管理服務。

## 設計理念

開發環境中管理多個服務（前端 dev server、後端 API、資料庫等）往往需要記住多個啟動指令。本指令一次性分析專案，生成 PM2 生態系設定，並自動建立一組 Claude 指令檔，讓後續服務管理只需一個簡短指令。

特別針對 Windows 環境做了適配（`.cjs` 設定檔、Node.js 路徑、PowerShell 腳本）。

**服務偵測支援：**

| 框架 | 偵測方式 | 預設端口 |
|------|----------|---------|
| Vite | vite.config.* | 5173 |
| Next.js | next.config.* | 3000 |
| Nuxt | nuxt.config.* | 3000 |
| Express/Node | server/backend/api 目錄 | 3000 |
| FastAPI/Flask | requirements.txt / pyproject.toml | 8000 |
| Go | go.mod / main.go | 8080 |

## 使用情境

- 第一次在專案中設置 PM2 服務管理
- 專案新增了新服務，需要更新 PM2 設定
- 希望用簡短的 Claude 指令管理開發環境

## 使用範例

```bash
# 基本初始化（自動偵測所有服務）
/pm2

# 指定專案路徑
/pm2 /path/to/project
```

**生成的檔案：**
```
project/
├── ecosystem.config.cjs          # PM2 主設定檔
├── {backend}/start.cjs           # Python 服務包裝腳本（如有）
└── .claude/commands/
    ├── pm2-all.md                # 啟動所有服務
    ├── pm2-all-stop.md           # 停止所有服務
    ├── pm2-all-restart.md        # 重啟所有服務
    ├── pm2-{port}.md             # 啟動單一服務
    ├── pm2-{port}-stop.md        # 停止單一服務
    ├── pm2-logs.md               # 查看所有日誌
    └── pm2-status.md             # 查看服務狀態
```

**初始化後常用指令：**
```bash
pm2 start ecosystem.config.cjs && pm2 save  # 首次啟動
pm2 start all       # 啟動所有
pm2 stop all        # 停止所有
pm2 logs            # 查看日誌
pm2 monit           # 監控面板
```
