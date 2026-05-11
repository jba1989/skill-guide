# Plankton 程式碼品質

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:plankton-code-quality`

## 描述功能

整合 Plankton（作者：@alxfazio），一套在每次檔案編輯時透過 PostToolUse Hooks 自動執行格式化和 Linting 的程式碼品質強制系統。當有問題未被修正時，會啟動 Claude 子程序自動修復，並根據違規複雜度路由至不同 AI 模型（Haiku/Sonnet/Opus）。

## 設計理念

### 三階段架構

每次 Claude Code 編輯或寫入檔案時，`multi_linter.sh` PostToolUse Hook 執行：

1. **階段 1：自動格式化**（靜默）— 執行格式化工具，靜默修復 40-50% 的問題
2. **階段 2：收集違規**（JSON）— 執行 Linter 並收集無法自動修復的違規
3. **階段 3：委派 + 驗證**— 根據違規複雜度路由至 AI 模型：
   - **Haiku**：格式化、import、樣式問題（120s 超時）
   - **Sonnet**：複雜度、重構問題（300s 超時）
   - **Opus**：型別系統、深度推理問題（600s 超時）

### 設定保護機制

防止 AI 修改 Linter 設定檔而非修復程式碼：
- **PreToolUse Hook**：阻擋對 Linter 設定檔的編輯
- **Stop Hook**：在 Session 結束時透過 `git diff` 偵測設定檔變更

## 使用情境

- 希望每次檔案編輯時自動格式化和 Linting（而非只在 Commit 時）
- 需要防止 AI 修改 Linter 設定以通過檢查
- 希望根據問題複雜度自動路由至合適 AI 模型
- 使用多種語言開發（Python、TypeScript、Shell、YAML、JSON、TOML、Markdown、Dockerfile）

## 使用範例

### 快速開始

```bash
# 安裝核心依賴
brew install jaq ruff uv

# 安裝 Python Linter
uv sync --all-extras

# 啟動 Claude Code（Hook 自動啟用）
claude
```

### 設定檔（`.claude/hooks/config.json`）

```json
{
  "languages": {
    "python": true,
    "typescript": {
      "enabled": true,
      "biome_nursery": "warn"
    }
  },
  "phases": {
    "auto_format": true,
    "subprocess_delegation": true
  },
  "subprocess": {
    "tiers": {
      "haiku":  { "timeout": 120, "max_turns": 10 },
      "sonnet": { "timeout": 300, "max_turns": 10 },
      "opus":   { "timeout": 600, "max_turns": 15 }
    },
    "volume_threshold": 5
  }
}
```

### 環境變數控制

| 變數 | 用途 |
|------|------|
| `HOOK_SKIP_SUBPROCESS=1` | 跳過階段 3，直接回報違規 |
| `HOOK_SUBPROCESS_TIMEOUT=N` | 覆蓋分層超時設定 |
| `HOOK_DEBUG_MODEL=1` | 記錄模型選擇決策 |
| `HOOK_SKIP_PM=1` | 繞過套件管理器強制 |

### 各語言所需工具

| 語言 | 必要 | 選用 |
|------|------|------|
| Python | `ruff`, `uv` | `ty`, `bandit` |
| TypeScript/JS | `biome` | `oxlint`, `semgrep` |
| Shell | `shellcheck`, `shfmt` | — |
| Markdown | `markdownlint-cli2` | — |
