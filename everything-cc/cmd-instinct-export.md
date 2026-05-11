# /instinct-export 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/instinct-export [--domain 名稱] [--min-confidence 值] [--output 路徑] [--scope 範圍]`

## 描述功能

將已學習的 instincts（直覺規則）匯出為可共享的 YAML 格式檔案。支援按領域、信心度篩選，以及指定匯出範圍（專案或全域）。適合與隊友共享、在新電腦上還原設定，或貢獻到專案慣例中。

## 設計理念

instincts 是 Claude Code 透過持續學習系統累積的個人化知識。匯出功能讓這些知識可以跨裝置、跨成員共享，建立團隊共同的最佳實踐知識庫。YAML 格式易於閱讀和版本控制。

## 使用情境

- 與隊友共享個人累積的最佳實踐
- 換新電腦時還原 instincts 設定
- 將高信心度的 instincts 貢獻到專案慣例
- 備份當前的學習成果
- 只匯出特定領域（如 testing、security）的 instincts

## 使用範例

**匯出所有 instincts：**
```
/instinct-export
```

**只匯出 testing 領域的 instincts：**
```
/instinct-export --domain testing
```

**只匯出高信心度（70% 以上）的 instincts：**
```
/instinct-export --min-confidence 0.7
```

**匯出到指定檔案：**
```
/instinct-export --output team-instincts.yaml
```

**只匯出專案範圍的 instincts：**
```
/instinct-export --scope project --output project-instincts.yaml
```

**輸出格式範例（YAML）：**
```yaml
# Instincts Export
# Generated: 2025-01-22
# Count: 12 instincts

---
id: prefer-functional-style
trigger: "when writing new functions"
confidence: 0.8
domain: code-style
source: session-observation
scope: project
project_name: my-app
---
# Prefer Functional Style

## Action
Use functional patterns over classes.
```

**可用旗標：**

| 旗標 | 說明 |
|------|------|
| `--domain <名稱>` | 只匯出指定領域 |
| `--min-confidence <值>` | 最低信心度門檻（0-1） |
| `--output <路徑>` | 輸出檔案路徑（省略則輸出到 stdout） |
| `--scope <project\|global\|all>` | 匯出範圍（預設：all） |

**相關指令：** `/instinct-import`、`/instinct-status`
