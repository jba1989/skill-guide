# /setup-pm 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/setup-pm`

## 描述功能

設定專案或全域的偏好套件管理器（npm / pnpm / yarn / bun）。此指令不會呼叫 AI 模型（`disable-model-invocation: true`），而是直接執行設定腳本。

## 設計理念

ECC 的許多工具在執行 JavaScript 指令時需要知道應使用哪個套件管理器。不同的專案、團隊可能有不同偏好。本指令提供優先級明確的偵測機制，並允許在全域或專案層級覆寫。

**偵測優先順序（高到低）：**
1. 環境變數 `CLAUDE_PACKAGE_MANAGER`
2. 專案設定 `.claude/package-manager.json`
3. `package.json` 的 `packageManager` 欄位
4. Lock 檔案（package-lock.json / yarn.lock / pnpm-lock.yaml / bun.lockb）
5. 全域設定 `~/.claude/package-manager.json`
6. 備援：依序優先 pnpm > bun > yarn > npm

## 使用情境

- 首次設置專案，指定要使用的套件管理器
- 切換到不同的套件管理器（如從 npm 改用 pnpm）
- 設定全域偏好，讓所有專案預設使用特定套件管理器
- 確認目前偵測到的套件管理器是否正確

## 使用範例

```bash
# 偵測目前使用的套件管理器
/setup-pm --detect

# 設定全域偏好
/setup-pm --global pnpm

# 設定此專案的偏好
/setup-pm --project bun

# 列出所有可用的套件管理器
/setup-pm --list
```

**設定檔格式：**

全域設定（`~/.claude/package-manager.json`）：
```json
{
  "packageManager": "pnpm"
}
```

專案設定（`.claude/package-manager.json`）：
```json
{
  "packageManager": "bun"
}
```

**環境變數覆寫（最高優先級）：**
```bash
export CLAUDE_PACKAGE_MANAGER=pnpm
```
