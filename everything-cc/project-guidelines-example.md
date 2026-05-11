# 專案指南範例

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:project-guidelines-example`

## 描述功能

這是一個專案特定技能的範本，展示如何為特定專案建立 Claude Code 指南。以真實生產應用程式 Zenith（AI 驅動的客戶探索平台）為基礎，包含架構概覽、檔案結構、程式碼模式、測試要求和部署工作流程。

## 設計理念

- 專案技能提供當前專案的具體指南，而非通用建議
- 包含架構圖、檔案結構、程式碼模式和測試需求
- 作為新專案的快速入門範本
- 確保所有開發者遵循一致的程式碼慣例

## 使用情境

- 為新專案建立 Claude Code 專案指南
- 作為專案特定技能的範本和靈感來源
- 在處理特定專案時提供完整的上下文
- 確保 AI 遵循專案特定的程式碼規範和架構決策

## 使用範例

### 範本技術堆疊（Zenith 專案）

```
前端：Next.js 15（App Router）+ TypeScript + React
後端：FastAPI（Python）+ Pydantic
資料庫：Supabase（PostgreSQL）
AI：Claude API + 工具呼叫和結構化輸出
部署：Google Cloud Run
測試：Playwright（E2E）、pytest（後端）、React Testing Library
```

### API 回應格式（FastAPI）

```python
from pydantic import BaseModel
from typing import Generic, TypeVar, Optional

T = TypeVar('T')

class ApiResponse(BaseModel, Generic[T]):
    success: bool
    data: Optional[T] = None
    error: Optional[str] = None

    @classmethod
    def ok(cls, data: T) -> "ApiResponse[T]":
        return cls(success=True, data=data)

    @classmethod
    def fail(cls, error: str) -> "ApiResponse[T]":
        return cls(success=False, error=error)
```

### Claude AI 整合（結構化輸出）

```python
from anthropic import Anthropic
from pydantic import BaseModel

class AnalysisResult(BaseModel):
    summary: str
    key_points: list[str]
    confidence: float

async def analyze_with_claude(content: str) -> AnalysisResult:
    client = Anthropic()
    response = client.messages.create(
        model="claude-sonnet-4-5-20250514",
        max_tokens=1024,
        messages=[{"role": "user", "content": content}],
        tools=[{
            "name": "provide_analysis",
            "description": "Provide structured analysis",
            "input_schema": AnalysisResult.model_json_schema()
        }],
        tool_choice={"type": "tool", "name": "provide_analysis"}
    )
    tool_use = next(b for b in response.content if b.type == "tool_use")
    return AnalysisResult(**tool_use.input)
```

### 關鍵規則

1. 不使用 Emoji（程式碼、註解、文件）
2. 不可變性（Immutability）— 永不改變物件或陣列
3. TDD — 先寫測試再實作
4. 最低 80% 覆蓋率
5. 小而專注的檔案（200-400 行典型，800 行上限）
6. 生產程式碼中不使用 `console.log`
7. 使用 try/catch 進行錯誤處理
8. 使用 Pydantic/Zod 進行輸入驗證
