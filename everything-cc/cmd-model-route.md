# /model-route 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/model-route`

## 描述功能

根據任務的複雜度與預算，推薦最適合的 AI 模型層級（Haiku / Sonnet / Opus）。分析任務特性後，給出推薦模型、信心程度、理由，以及備用模型。

## 設計理念

不同任務需要不同能力等級的模型，盲目使用最強模型會造成成本浪費，使用太弱的模型則影響品質。本指令提供一個決策框架，讓開發者快速做出「剛好夠用」的模型選擇，兼顧品質與成本效益。

路由邏輯：
- **Haiku**：確定性高、低風險的機械式修改（成本最低）
- **Sonnet**：實作與重構的預設選擇（品質與成本平衡）
- **Opus**：架構決策、深度審查、需求模糊的複雜任務（能力最強）

## 使用情境

- 開始一個新任務前，不確定用哪個模型
- 需要控制 API 呼叫成本時
- 評估任務複雜度並取得模型建議
- 在多 Agent 系統中為子任務挑選適當模型層級

## 使用範例

```bash
# 基本用法（描述任務）
/model-route refactor the user authentication module

# 指定預算限制
/model-route add dark mode toggle --budget low

# 複雜架構任務
/model-route redesign the database schema for multi-tenancy --budget high
```

**輸出格式範例：**
```
推薦模型：Sonnet
信心程度：High
理由：重構任務屬於中等複雜度，Sonnet 是實作類任務的預設選擇
備用模型：Opus（若重構涉及複雜架構決策）
```
