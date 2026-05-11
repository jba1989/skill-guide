# 安全掃描

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:security-scan`

## 描述功能

使用 [AgentShield](https://github.com/affaan-m/agentshield) 稽核 Claude Code 設定（`.claude/` 目錄）的安全漏洞、設定錯誤和注入風險。掃描 CLAUDE.md、settings.json、MCP 伺服器、Hook 和 Agent 定義。

## 設計理念

- 自動掃描 Claude Code 設定中的安全問題
- 提供 A-F 評分制度，清楚顯示安全狀態
- 支援自動修復（僅修復標記為可自動修復的項目）
- 可透過 Opus 深度分析執行三 Agent 攻防管道（紅隊/藍隊/稽核師）

## 使用情境

- 設定新的 Claude Code 專案時
- 修改 `.claude/settings.json`、`CLAUDE.md` 或 MCP 設定後
- 提交設定變更前
- 加入有現有 Claude Code 設定的新 Repository 時
- 定期安全衛生檢查

## 使用範例

### 基本掃描

```bash
# 安裝 AgentShield
npm install -g ecc-agentshield

# 掃描當前專案
npx ecc-agentshield scan

# 指定路徑掃描
npx ecc-agentshield scan --path /path/to/.claude

# 設定最低嚴重性過濾
npx ecc-agentshield scan --min-severity medium
```

### 輸出格式

```bash
# 終端輸出（預設）— 含評分的彩色報告
npx ecc-agentshield scan

# JSON — 用於 CI/CD 整合
npx ecc-agentshield scan --format json

# HTML — 自包含暗色主題報告
npx ecc-agentshield scan --format html > security-report.html
```

### 自動修復

```bash
npx ecc-agentshield scan --fix
```

### Opus 深度分析（三 Agent 管道）

```bash
export ANTHROPIC_API_KEY=your-key
npx ecc-agentshield scan --opus --stream
```

執行：
1. **攻擊者（紅隊）** — 尋找攻擊向量
2. **防禦者（藍隊）** — 建議強化措施
3. **稽核師（最終裁決）** — 整合兩者觀點

### 掃描的檔案與檢查項目

| 檔案 | 檢查項目 |
|------|---------|
| `CLAUDE.md` | 硬編碼機密、自動執行指令、提示注入模式 |
| `settings.json` | 過於寬鬆的允許清單、缺少拒絕清單、危險繞過旗標 |
| `mcp.json` | 風險 MCP 伺服器、硬編碼 env 機密、npx 供應鏈風險 |
| `hooks/` | 透過插值進行指令注入、資料外洩、靜默錯誤抑制 |
| `agents/*.md` | 不受限制的工具存取、提示注入面、缺少模型規格 |

### 嚴重性等級

| 等級 | 分數 | 含義 |
|------|------|------|
| A | 90-100 | 安全設定 |
| B | 75-89 | 輕微問題 |
| C | 60-74 | 需要關注 |
| D | 40-59 | 重大風險 |
| F | 0-39 | 關鍵漏洞 |

### GitHub Action

```yaml
- uses: affaan-m/agentshield@v1
  with:
    path: '.'
    min-severity: 'medium'
    fail-on-findings: true
```
