# fal.ai Media Generation

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:fal-ai-media`

## 描述功能

透過 fal.ai MCP 進行統一的媒體生成，支援圖片（Nano Banana）、影片（Seedance、Kling、Veo 3）和音訊（CSM-1B、ThinkSound）。從文字提示或圖片輸入生成各種媒體內容，並提供成本估算功能。

## 設計理念

統一的媒體生成介面，透過單一 MCP 伺服器存取多個 AI 模型。使用備援鏈策略：從低成本模型開始迭代提示，確認效果後再使用高品質模型生成最終成品。生成前先估算成本，避免意外費用。

## 使用情境

- 使用者想從文字提示生成圖片
- 從文字或圖片建立影片
- 生成語音、音樂或音效
- 任何媒體生成任務
- 使用者說「generate image」、「create video」、「text to speech」、「make a thumbnail」或類似表達

## 使用範例

### MCP 設定

在 `~/.claude.json` 中加入：
```json
"fal-ai": {
  "command": "npx",
  "args": ["-y", "fal-ai-mcp-server"],
  "env": { "FAL_KEY": "YOUR_FAL_KEY_HERE" }
}
```

在 [fal.ai](https://fal.ai) 取得 API 金鑰。

### MCP 工具列表

| 工具 | 說明 |
|------|------|
| `search` | 依關鍵字尋找可用模型 |
| `find` | 取得模型詳情和參數 |
| `generate` | 以參數執行模型 |
| `result` | 查詢非同步生成狀態 |
| `estimate_cost` | 估算生成費用 |
| `upload` | 上傳檔案作為輸入 |

### 圖片生成

**Nano Banana 2（快速，適合迭代）：**
```
generate(
  app_id: "fal-ai/nano-banana-2",
  input_data: {
    "prompt": "a futuristic cityscape at sunset, cyberpunk style",
    "image_size": "landscape_16_9",
    "num_images": 1,
    "seed": 42
  }
)
```

**Nano Banana Pro（高畫質，適合最終輸出）：**
```
generate(
  app_id: "fal-ai/nano-banana-pro",
  input_data: {
    "prompt": "professional product photo of wireless headphones on marble surface, studio lighting",
    "image_size": "square",
    "guidance_scale": 7.5
  }
)
```

### 影片生成

**Seedance 1.0 Pro（文字 → 影片）：**
```
generate(
  app_id: "fal-ai/seedance-1-0-pro",
  input_data: {
    "prompt": "a drone flyover of a mountain lake at golden hour, cinematic",
    "duration": "5s",
    "aspect_ratio": "16:9"
  }
)
```

**Veo 3（Google DeepMind，含生成音效）：**
```
generate(
  app_id: "fal-ai/veo-3",
  input_data: {
    "prompt": "a bustling Tokyo street market at night, neon signs, crowd noise",
    "aspect_ratio": "16:9"
  }
)
```

**圖片 → 影片：**
```
# 先上傳來源圖片
upload(file_path: "/path/to/image.png")
# 再以圖片輸入生成影片
generate(
  app_id: "fal-ai/seedance-1-0-pro",
  input_data: {
    "prompt": "camera slowly zooms out, gentle wind moves the trees",
    "image_url": "<uploaded_image_url>",
    "duration": "5s"
  }
)
```

### 音訊生成

**CSM-1B（對話式語音）：**
```
generate(
  app_id: "fal-ai/csm-1b",
  input_data: {
    "text": "Hello, welcome to the demo. Let me show you how this works.",
    "speaker_id": 0
  }
)
```

**ThinkSound（影片配音）：**
```
generate(
  app_id: "fal-ai/thinksound",
  input_data: {
    "video_url": "<video_url>",
    "prompt": "ambient forest sounds with birds chirping"
  }
)
```

### 成本估算

```
estimate_cost(
  estimate_type: "unit_price",
  endpoints: {
    "fal-ai/nano-banana-pro": { "unit_quantity": 1 }
  }
)
```

### 使用技巧

- 使用 `seed` 在迭代提示時獲得可重現的結果
- 從低成本模型（Nano Banana 2）開始迭代提示，確認後再用 Pro 版本生成最終版本
- 影片提示保持描述性但簡潔，重點放在動態和場景
- 圖片 → 影片比純文字 → 影片產生更可控的結果
- 執行昂貴的影片生成前先執行 `estimate_cost`
