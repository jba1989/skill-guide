# Zeabur 部署專案

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-deploy`

## 描述功能

將本地專案或程式碼庫部署到 Zeabur 平台。支援兩種部署方式：直接部署（預設，無需 Git）與 Git 部署（透過 GitHub 連結，支援自動重新部署）。部署前需先確認目標 Zeabur 專案，若專案不存在需先建立。

## 設計理念

預設採用直接部署模式，只需指定 `--project-id` 即可將當前目錄部署至 Zeabur，無需 Git 歷史記錄或 GitHub 帳號，最為快速簡便。Git 部署模式僅在用戶明確需要 CI/CD 自動觸發重新部署時才使用。成功部署後建議將 Project ID 和 Service ID 儲存至 `CLAUDE.md`，方便後續直接部署。

## 使用情境

- 用戶說「部署這個」或「部署到 Zeabur」
- 想將本地應用程式快速上線到 Zeabur
- 需要重新部署到既有的服務（更新版本）
- 用戶明確要求透過 GitHub 進行 CI/CD 自動部署

## 使用範例

**直接部署（預設方式）**

先確認目標專案（若無則需先建立）：

```bash
npx zeabur@latest project list -i=false --json
```

部署當前目錄（自動建立新服務）：

```bash
npx zeabur@latest deploy --project-id <project-id> --json
```

指定服務名稱：

```bash
npx zeabur@latest deploy --project-id <project-id> --name my-app --json
```

重新部署到既有服務：

```bash
npx zeabur@latest deploy --project-id <project-id> --service-id <service-id> --json
```

**Git 部署（用戶明確要求時）**

```bash
# 1. 推送程式碼到 GitHub
git init && git add . && git commit -m "Initial commit"
gh repo create my-app --public --source=. --push

# 2. 取得 GitHub Repo ID
REPO_ID=$(gh api repos/OWNER/my-app --jq .id)

# 3. 透過 GitHub 部署
npx zeabur@latest service deploy --json -i=false \
  --project-id $PROJECT_ID \
  --template GIT \
  --repo-id $REPO_ID \
  --branch-name main
```

**旗標說明**

| 旗標 | 必填 | 說明 |
|------|------|------|
| `--project-id` | 是 | 目標專案 ID |
| `--json` | 建議 | 以 JSON 格式輸出 |
| `--name` | 否 | 服務名稱（預設為目錄名稱） |
| `--service-id` | 否 | 重新部署到指定服務 |

> 注意：請勿使用 `--create`、`-r` 或 `--region` 旗標。若需建立新專案請使用 `zeabur-project-create` 技能。
