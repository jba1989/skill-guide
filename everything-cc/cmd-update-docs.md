# /update-docs 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/update-docs`

## 描述功能

從程式碼的真實狀態（source of truth）同步更新文件，包括可用的指令參考、環境變數說明、貢獻指南（CONTRIBUTING.md），以及運營手冊（RUNBOOK.md）。同時偵測超過 90 天未更新且可能已過時的文件。

## 設計理念

文件最大的問題是「與程式碼脫節」。本指令的核心原則：
- **從程式碼生成，而非手動維護**：`package.json` 中的 scripts 決定指令參考，`.env.example` 決定環境變數文件
- **保留手動撰寫的段落**：只更新自動生成的區塊（以 `<!-- AUTO-GENERATED -->` 標記），不影響人工撰寫的說明
- **不主動建立新文件**：只在指令明確要求時才建立新文件，避免生成不必要的文件

**單一真實來源對應：**
| 來源 | 生成的文件內容 |
|------|--------------|
| `package.json` scripts | 可用指令參考表 |
| `.env.example` | 環境變數說明（必填/選填） |
| `openapi.yaml` / route 檔案 | API 端點參考 |
| `Dockerfile` / `docker-compose.yml` | 基礎設施設置文件 |

## 使用情境

- 新增 npm scripts 或修改啟動指令後更新文件
- 新增環境變數後更新 `.env` 說明
- 定期同步文件與程式碼的實際狀態
- 找出可能已過時的陳舊文件

## 使用範例

```bash
# 同步所有文件
/update-docs
```

**輸出摘要範例：**
```
Documentation Update
──────────────────────────────
Updated:  docs/CONTRIBUTING.md (scripts table)
Updated:  docs/ENV.md (3 new variables)
Flagged:  docs/DEPLOY.md (142 days stale)
Skipped:  docs/API.md (no changes detected)
──────────────────────────────
```

**CONTRIBUTING.md 更新內容：**
- 開發環境設置（先決條件、安裝步驟）
- 可用 scripts 及用途
- 測試程序
- 程式碼風格規範
- PR 提交清單

**RUNBOOK.md 更新內容：**
- 部署步驟
- 健康檢查端點
- 常見問題與修復方式
- 回滾程序
- 告警與升級路徑
