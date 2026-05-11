# 正則表達式 vs LLM 結構化文字解析

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:regex-vs-llm-structured-text`

## 描述功能

提供解析結構化文字時在正則表達式（Regex）和 LLM 之間選擇的決策框架。核心見解：Regex 處理 95-98% 的案例，成本低且確定性高；僅將昂貴的 LLM 呼叫保留給剩餘的邊緣案例。

## 設計理念

- 先嘗試 Regex，只有在低信心情況下才使用 LLM
- 透過信心評分（Confidence Scoring）程式化識別需要 LLM 協助的情況
- LLM 驗證使用最便宜的模型（Haiku 等級即足夠）
- 所有解析的物件採用不可變設計（frozen=True）

## 使用情境

- 解析有重複模式的結構化文字（測驗題、表單、表格）
- 決定使用 Regex 還是 LLM 進行文字擷取
- 建構結合兩者方式的混合流水線
- 優化文字處理的成本/準確率權衡

## 使用範例

### 決策框架

```
文字格式是否一致且重複？
├── 是（> 90% 遵循模式）→ 從 Regex 開始
│   ├── Regex 處理 95%+ → 完成，不需要 LLM
│   └── Regex 處理 < 95% → 僅對邊緣案例加入 LLM
└── 否（自由形式、高度變化）→ 直接使用 LLM
```

### 架構模式

```python
from dataclasses import dataclass
import re

@dataclass(frozen=True)  # 不可變
class ParsedItem:
    id: str
    text: str
    choices: tuple[str, ...]
    answer: str
    confidence: float = 1.0

def parse_structured_text(content: str) -> list[ParsedItem]:
    """主要使用 Regex 解析（處理 95-98% 的案例）"""
    pattern = re.compile(
        r"(?P<id>\d+)\.\s*(?P<text>.+?)\n"
        r"(?P<choices>(?:[A-D]\..+?\n)+)"
        r"Answer:\s*(?P<answer>[A-D])",
        re.MULTILINE | re.DOTALL,
    )
    items = []
    for match in pattern.finditer(content):
        choices = tuple(
            c.strip() for c in re.findall(r"[A-D]\.\s*(.+)", match.group("choices"))
        )
        items.append(ParsedItem(
            id=match.group("id"),
            text=match.group("text").strip(),
            choices=choices,
            answer=match.group("answer"),
        ))
    return items
```

### 信心評分

```python
@dataclass(frozen=True)
class ConfidenceFlag:
    item_id: str
    score: float
    reasons: tuple[str, ...]

def score_confidence(item: ParsedItem) -> ConfidenceFlag:
    reasons = []
    score = 1.0

    if len(item.choices) < 3:
        reasons.append("few_choices")
        score -= 0.3

    if not item.answer:
        reasons.append("missing_answer")
        score -= 0.5

    if len(item.text) < 10:
        reasons.append("short_text")
        score -= 0.2

    return ConfidenceFlag(
        item_id=item.id,
        score=max(0.0, score),
        reasons=tuple(reasons),
    )
```

### 真實世界指標（410 個測驗題流水線）

| 指標 | 數值 |
|------|------|
| Regex 成功率 | 98.0% |
| 低信心項目 | 8 個（2.0%）|
| 需要 LLM 呼叫 | 約 5 個 |
| 相比全用 LLM 的成本節省 | 約 95% |
| 測試覆蓋率 | 93% |

### 要避免的反模式

- 當 Regex 能處理 95%+ 案例時，仍將所有文字送給 LLM（昂貴且緩慢）
- 對自由形式、高度變化的文字使用 Regex
- 跳過信心評分，寄望 Regex 完美運作
- 在清理/驗證步驟中改變解析物件（應返回新實例）
