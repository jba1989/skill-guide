# 影片編輯

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:video-editing`

## 描述功能

提供 AI 輔助影片編輯工作流程，用於剪輯、結構化和擴充真實素材。涵蓋從原始拍攝到 FFmpeg、Remotion、ElevenLabs、fal.ai 再到 Descript 或 CapCut 最終潤色的完整流水線。**核心原則：AI 影片編輯的價值在於壓縮，而非生成。**

## 設計理念

- 停止讓 AI 創造整部影片，開始用它來壓縮、結構化和擴充真實素材
- 每個工具層有特定職責，不跨層混用
- 先搞對故事結構，再處理任何視覺元素
- AI 清理重複性工作，最終創意決策由人完成

## 使用情境

- 使用者想要編輯、剪輯或結構化影片素材
- 將長錄影轉換為短形式內容
- 從原始拍攝建立 Vlog、教學或示範影片
- 為現有影片新增疊加、字幕、音樂或旁白
- 為不同平台重新框架影片（YouTube、TikTok、Instagram）

## 使用範例

### 完整工作流程（六層）

```
Screen Studio / 原始素材
  → Claude / Codex（轉錄、結構化、產生 FFmpeg 指令）
  → FFmpeg（確定性剪輯、格式轉換）
  → Remotion（疊加、動態圖形）
  → ElevenLabs / fal.ai（旁白、音樂、音效）
  → Descript 或 CapCut（最終剪接、字幕、色彩分級）
```

### FFmpeg 基本指令

```bash
# 依時間戳記擷取片段
ffmpeg -i raw.mp4 -ss 00:12:30 -to 00:15:45 -c copy segment_01.mp4

# 串接片段
for f in segments/*.mp4; do echo "file '$f'"; done > concat.txt
ffmpeg -f concat -safe 0 -i concat.txt -c copy assembled.mp4

# 正規化音訊
ffmpeg -i segment.mp4 -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:v copy normalized.mp4

# 重新框架為社群媒體格式
# 16:9 轉 9:16（中心裁切）
ffmpeg -i input.mp4 -vf "crop=ih*9/16:ih,scale=1080:1920" vertical.mp4
```

### Remotion 基本組合

```tsx
import { AbsoluteFill, Sequence, Video } from "remotion";

export const VlogComposition: React.FC = () => (
  <AbsoluteFill>
    <Sequence from={0} durationInFrames={300}>
      <Video src="/segments/intro.mp4" />
    </Sequence>
    {/* 標題疊加 */}
    <Sequence from={30} durationInFrames={90}>
      <AbsoluteFill style={{ justifyContent: "center", alignItems: "center" }}>
        <h1 style={{ fontSize: 72, color: "white" }}>AI 編輯堆疊</h1>
      </AbsoluteFill>
    </Sequence>
  </AbsoluteFill>
);
```

### 各工具最適用情境

| 工具 | 強項 | 弱項 |
|------|------|------|
| Claude / Codex | 組織、規劃、產生程式碼 | 非最終創意判斷 |
| FFmpeg | 確定性剪輯、批量處理 | 無視覺編輯 UI |
| Remotion | 可程式化疊加、可重用範本 | 非開發者學習曲線 |
| ElevenLabs | 語音、旁白、音效 | 非工作流程核心 |
| Descript / CapCut | 最終剪接、字幕、潤色 | 手動，不可自動化 |

### 社群媒體格式

| 平台 | 長寬比 | 解析度 |
|------|-------|-------|
| YouTube | 16:9 | 1920x1080 |
| TikTok / Reels | 9:16 | 1080x1920 |
| Instagram Feed | 1:1 | 1080x1080 |
| X / Twitter | 16:9 或 1:1 | 1280x720 或 720x720 |
