# Crosspost

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:crosspost`

## 描述功能

跨多個社群平台（X、LinkedIn、Threads、Bluesky）分發內容，針對每個平台進行原生化改寫。永遠不會在跨平台時發布完全相同的內容，確保每個平台都獲得符合其文化與格式的版本。

## 設計理念

每個社群平台都有獨特的文化、受眾習慣和技術限制。直接複製貼上內容是無效的做法，必須針對每個平台進行改寫：主平台優先，再依序改寫次要平台。一次聚焦一個核心訊息，分散注意力的多重訊息應拆分為多篇貼文。

## 使用情境

- 使用者想同時在多個平台發布內容
- 發布產品公告、上線通知或更新消息
- 將一個平台的貼文改寫給其他平台
- 使用者說「crosspost」、「post everywhere」、「share on all platforms」或「distribute this」

## 使用範例

### 各平台規格

| 平台 | 字數上限 | 連結處理 | 標籤 | 媒體 |
|------|---------|---------|------|------|
| X | 280 字（Premium 4000） | 計入字數 | 最多 1-2 個 | 圖片、影片、GIF |
| LinkedIn | 3000 字 | 不計入字數 | 3-5 個相關標籤 | 圖片、影片、文件、輪播 |
| Threads | 500 字 | 獨立連結附件 | 通常不用 | 圖片、影片 |
| Bluesky | 300 字 | 透過 facets 富文字 | 不用（用 feeds） | 圖片 |

### 工作流程

1. **主平台優先**：先發布主平台版本，取得貼文 URL
2. **識別目標平台**：確認要發布的平台及優先順序
3. **各平台改寫**：針對每個平台風格調整內容
4. **錯開時間**：次要平台間隔 30-60 分鐘發布

### 產品上線範例

**X 版本：**
```
We just shipped [feature].
[One specific impressive thing]
[Link]
```

**LinkedIn 版本：**
```
Excited to share: we just launched [feature] at [Company].

Here's why it matters:
[2-3 short paragraphs with context]
[Takeaway for the audience]
[Link]
```

**Threads 版本：**
```
just shipped something cool — [feature]
[casual explanation]
link in bio
```

### 發布前品質檢查

- [ ] 每個平台版本對該平台讀起來自然
- [ ] 各平台內容不完全相同
- [ ] 符合各平台字數限制
- [ ] 連結有效且放置位置適當
- [ ] 語調符合平台慣例
- [ ] 媒體尺寸正確
