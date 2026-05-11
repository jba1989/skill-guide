# VideoDB

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:videodb`

## 描述功能

提供視訊、音訊和直播串流的感知（See）、理解（Understand）和行動（Act）能力。支援從本機檔案、URL、RTSP/直播進行攝取，返回可播放串流連結；建立視覺/語意/時序索引並搜尋帶時間戳記的片刻；以及轉碼、時間軸編輯、生成媒體資產，以及桌面螢幕擷取。

## 設計理念

- 所有受 VideoDB 支援的操作（剪輯、字幕、音訊疊加、轉碼）都在伺服器端處理
- 不使用 ffmpeg、moviepy 或本機編碼工具（當 VideoDB 支援該操作時）
- 使用 python-dotenv 從環境或 `.env` 檔案載入 API Key
- 使用 try/except 包裝搜尋操作（找不到結果時拋出例外）

## 使用情境

### 桌面感知
- 啟動/停止桌面 Session（螢幕、麥克風、系統音訊）
- 即時上下文串流和儲存 Session 記憶
- 在直播或桌面擷取上執行即時警示/觸發器

### 影片攝取與串流
- 攝取檔案或 URL，返回可播放的網頁串流連結
- 轉碼/正規化：編解碼器、位元率、fps、解析度

### 索引與搜尋
- 建立視覺、語音和關鍵字索引
- 搜尋並返回帶時間戳記和可播放證據的精確片刻

## 使用範例

### 設定

```bash
pip install "videodb[capture]" python-dotenv
export VIDEO_DB_API_KEY=your-key  # 或儲存在 .env
```

### 基本使用

```python
from dotenv import load_dotenv
load_dotenv(".env")

import videodb
conn = videodb.connect()
coll = conn.get_collection()

# 上傳影片
video = coll.upload(url="https://example.com/video.mp4")
# 也支援 YouTube URL 和本機檔案路徑

# 轉錄與字幕
video.index_spoken_words(force=True)  # force=True 跳過已索引錯誤
text = video.get_transcript_text()
stream_url = video.add_subtitle()
```

### 搜尋影片

```python
from videodb.exceptions import InvalidRequestError

try:
    results = video.search("product demo")
    shots = results.get_shots()
    stream_url = results.compile()
except InvalidRequestError as e:
    if "No results found" in str(e):
        shots = []  # 視為空結果
    else:
        raise
```

### 時間軸編輯

```python
from videodb.timeline import Timeline
from videodb.asset import VideoAsset, TextAsset

timeline = Timeline(conn)
# 時間戳記驗證：start >= 0，start < end，end <= video.length
timeline.add_inline(VideoAsset(asset_id=video.id, start=10, end=30))
stream_url = timeline.generate_stream()
```

### 常見陷阱

| 情境 | 錯誤訊息 | 解決方案 |
|------|---------|---------|
| 已索引影片重新索引 | `Spoken word index already exists` | 使用 `force=True` |
| 場景索引已存在 | `Scene index with id XXXX already exists` | 從錯誤中提取現有 ID |
| 搜尋無結果 | `InvalidRequestError: No results found` | 捕捉例外，視為空結果 |
| 重新框架超時 | 長時間阻塞 | 使用 `start/end` 限制片段，或傳 `callback_url` |
| 時間軸負時間戳記 | 靜默產生損壞串流 | 建立 `VideoAsset` 前驗證 `start >= 0` |
