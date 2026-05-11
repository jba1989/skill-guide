# Zeabur AI Hub 管理

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-ai-hub`

## 描述功能

管理 Zeabur AI Hub 帳戶，包含查看帳戶狀態、API 金鑰管理、餘額儲值、用量查詢及自動儲值設定。AI Hub 提供 OpenAI 相容的 API 端點，支援 Claude、GPT、Gemini、DeepSeek、Grok 等主流大型語言模型。

## 設計理念

AI Hub 採用 OpenAI 相容協定，現有使用 OpenAI SDK 的應用程式只需更換 `baseURL` 即可切換至 AI Hub。提供東京（HND1）和舊金山（SFO1）兩個地區節點，用戶可選擇延遲最低的節點。API 金鑰只在建立時顯示一次，必須立即儲存。

## 使用情境

- 用戶提到「AI Hub」、「AI 點數」、「建立 API 金鑰」、「查看 AI 用量」
- 在 Zeabur 部署應用程式時需要 LLM API 服務
- 設定 OpenAI 相容的 API 端點（替代 OpenAI、Anthropic 直接 API）
- 管理 AI 服務費用（餘額、自動儲值）

## 使用範例

**API 端點說明**

| 地區 | 端點 |
|------|------|
| 東京（HND1） | `https://hnd1.aihub.zeabur.ai/v1` |
| 舊金山（SFO1） | `https://sfo1.aihub.zeabur.ai/v1` |

**快速開始（JavaScript/TypeScript）**

```javascript
import OpenAI from "openai";

const client = new OpenAI({
    baseURL: "https://hnd1.aihub.zeabur.ai/v1",
    apiKey: "sk-xxxxxxxxxxxxxxxx",
});

const stream = await client.chat.completions.create({
    model: "claude-sonnet-4-5",
    messages: [{ role: "user", content: "Hello!" }],
    stream: true,
});
```

**在 Zeabur 服務中使用（設定環境變數）**

```bash
OPENAI_API_KEY=sk-xxxxxxxxxxxxxxxx
OPENAI_BASE_URL=https://hnd1.aihub.zeabur.ai/v1
```

**查看 AI Hub 狀態**

```bash
npx zeabur@latest ai-hub status -i=false
```

**管理 API 金鑰**

```bash
# 列出所有金鑰
npx zeabur@latest ai-hub keys list -i=false

# 建立新金鑰
npx zeabur@latest ai-hub keys create --alias "my-app" -i=false

# 刪除金鑰
npx zeabur@latest ai-hub keys delete --key-id <key-id> -i=false
```

**儲值與用量**

```bash
# 儲值（整數美元）
npx zeabur@latest ai-hub add-balance --amount 10 -i=false

# 查看當月用量
npx zeabur@latest ai-hub usage -i=false

# 查看指定月份用量
npx zeabur@latest ai-hub usage --month 2026-03 -i=false
```

**設定自動儲值**

```bash
# 餘額低於 $5 時自動儲值 $20
npx zeabur@latest ai-hub auto-recharge --threshold 5 --amount 20 -i=false

# 停用自動儲值
npx zeabur@latest ai-hub auto-recharge --threshold 0 --amount 0 -i=false
```
