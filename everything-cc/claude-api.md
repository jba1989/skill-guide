# Claude API

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:claude-api`

## 描述功能

提供 Anthropic Claude API 在 Python 和 TypeScript 的使用模式，涵蓋 Messages API、串流（streaming）、工具使用（tool use）、視覺（vision）、延伸思考（extended thinking）、批次處理（batches）、提示快取（prompt caching），以及 Claude Agent SDK 的多步驟代理工作流程。

## 設計理念

Claude API 設計圍繞幾個核心優化策略：
- **提示快取**：重複的系統提示或上下文可快取，降低高達 90% 的快取 token 費用
- **批次 API**：非即時的大量處理可省 50% 費用
- **模型路由**：依任務複雜度選擇合適模型（Haiku 速度/成本、Sonnet 均衡、Opus 深度推理）
- **永不硬編碼 API 金鑰**，始終使用環境變數

## 使用情境

- 建立呼叫 Claude API 的應用程式
- 程式碼匯入 `anthropic`（Python）或 `@anthropic-ai/sdk`（TypeScript）
- 實作串流、工具使用、視覺或延伸思考功能
- 建立代理工作流程（Claude Agent SDK）
- 最佳化 API 費用、token 用量或延遲

## 使用範例

**Python SDK 基本用法：**

```python
import anthropic

client = anthropic.Anthropic()  # 從環境變數讀取 ANTHROPIC_API_KEY

message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    messages=[{"role": "user", "content": "解釋 async/await"}]
)
print(message.content[0].text)
```

**串流輸出：**

```python
with client.messages.stream(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    messages=[{"role": "user", "content": "寫一首關於程式設計的俳句"}]
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

**工具使用：**

```python
tools = [{
    "name": "get_weather",
    "description": "取得某地點的當前天氣",
    "input_schema": {
        "type": "object",
        "properties": {"location": {"type": "string"}},
        "required": ["location"]
    }
}]
# 處理工具呼叫回應，執行工具後將結果回傳給 Claude
```

**提示快取（降低重複上下文費用）：**

```python
message = client.messages.create(
    model="claude-sonnet-4-0",
    max_tokens=1024,
    system=[{"type": "text", "text": large_system_prompt, "cache_control": {"type": "ephemeral"}}],
    messages=[{"role": "user", "content": "關於快取上下文的問題"}]
)
# 查看快取使用狀況
print(f"Cache read: {message.usage.cache_read_input_tokens}")
```

**批次 API（大量非即時處理，省 50% 費用）：**

```python
batch = client.messages.batches.create(
    requests=[
        {"custom_id": f"req-{i}", "params": {"model": "claude-sonnet-4-0", ...}}
        for i, prompt in enumerate(prompts)
    ]
)
# 輪詢至完成，再取得結果
```

**費用最佳化策略：**

| 策略 | 節省幅度 | 適用情境 |
|------|---------|---------|
| 提示快取 | 高達 90%（快取 token） | 重複的系統提示或上下文 |
| 批次 API | 50% | 非即時的大量處理 |
| Haiku 替代 Sonnet | ~75% | 簡單任務、分類、提取 |
| 較短的 max_tokens | 變動 | 已知輸出較短時 |

**模型選擇：**

| 模型 | ID | 適用場景 |
|------|-----|---------|
| Opus 4.1 | `claude-opus-4-1` | 複雜推理、架構設計、研究 |
| Sonnet 4 | `claude-sonnet-4-0` | 均衡的程式設計、大多數開發任務 |
| Haiku 3.5 | `claude-3-5-haiku-latest` | 快速回應、高流量、成本敏感 |
