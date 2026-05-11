# Cost-Aware LLM Pipeline

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:cost-aware-llm-pipeline`

## 描述功能

LLM API 呼叫的成本優化模式集，結合模型路由（依任務複雜度）、預算追蹤、重試邏輯與提示快取，組成可組合的處理管線。在維持品質的前提下大幅降低 API 費用。

## 設計理念

透過四個核心技術組合控制成本：
1. **模型路由**：簡單任務用便宜模型，複雜任務才用昂貴模型
2. **不可變成本追蹤**：用凍結 dataclass 追蹤累積費用，避免狀態錯誤
3. **精確重試邏輯**：只重試暫時性錯誤（網路、速率限制），其他立即失敗
4. **提示快取**：對長系統提示使用快取，避免每次請求重複傳送

## 使用情境

- 建立呼叫 LLM API 的應用程式（Claude、GPT 等）
- 處理複雜度不一的批次項目
- 需要控制 API 費用在預算內
- 在複雜任務上維持品質的同時優化成本的多模型架構

## 使用範例

### 依複雜度路由模型

```python
MODEL_SONNET = "claude-sonnet-4-6"
MODEL_HAIKU = "claude-haiku-4-5-20251001"

def select_model(text_length: int, item_count: int, force_model: str | None = None) -> str:
    if force_model is not None:
        return force_model
    if text_length >= 10_000 or item_count >= 30:
        return MODEL_SONNET  # 複雜任務
    return MODEL_HAIKU  # 簡單任務（便宜 3-4 倍）
```

### 不可變成本追蹤

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CostTracker:
    budget_limit: float = 1.00
    records: tuple = ()

    def add(self, record) -> "CostTracker":
        return CostTracker(budget_limit=self.budget_limit, records=(*self.records, record))

    @property
    def over_budget(self) -> bool:
        return sum(r.cost_usd for r in self.records) > self.budget_limit
```

### 精確重試邏輯

```python
_RETRYABLE_ERRORS = (APIConnectionError, RateLimitError, InternalServerError)

def call_with_retry(func, *, max_retries=3):
    for attempt in range(max_retries):
        try:
            return func()
        except _RETRYABLE_ERRORS:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # 指數退避
```

### 提示快取

```python
messages = [{
    "role": "user",
    "content": [
        {"type": "text", "text": system_prompt, "cache_control": {"type": "ephemeral"}},
        {"type": "text", "text": user_input},
    ],
}]
```

### 2025-2026 定價參考

| 模型 | 輸入（$/1M tokens） | 輸出（$/1M tokens） | 相對成本 |
|------|---------------------|---------------------|---------|
| Haiku 4.5 | $0.80 | $4.00 | 1x |
| Sonnet 4.6 | $3.00 | $15.00 | ~4x |
| Opus 4.5 | $15.00 | $75.00 | ~19x |
