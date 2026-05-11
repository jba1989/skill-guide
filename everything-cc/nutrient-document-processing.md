# Nutrient 文件處理

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:nutrient-document-processing`

## 描述功能

整合 Nutrient DWS Processor API 進行文件處理，支援格式轉換、文字與表格擷取、OCR 掃描辨識、PII 資料遮蔽（Redact）、浮水印新增、數位簽章及 PDF 表單填寫。支援 PDF、DOCX、XLSX、PPTX、HTML 及多種圖片格式。

> **注意：** 此技能整合 Nutrient 商業 API，使用前請確認其授權條款。

## 設計理念

- 透過統一的 REST API 處理各種文件格式
- 所有請求以 multipart POST 傳送至 `https://api.nutrient.io/build`
- 支援多種操作串聯在單一請求中完成
- 提供 MCP Server 作為原生工具整合的替代方案

## 使用情境

- 文件格式轉換（PDF ↔ DOCX、HTML → PDF 等）
- 從 PDF 中擷取純文字或表格資料
- 對掃描文件或圖片進行 OCR（支援 100+ 語言）
- 分享前遮蔽 PII（個人識別資訊）
- 為草稿或機密文件添加浮水印
- 以數位方式簽署合約或協議
- 程式化填寫 PDF 表單

## 使用範例

### 初始設定

```bash
# 在 nutrient.io 申請免費 API Key
export NUTRIENT_API_KEY="pdf_live_..."
```

### 格式轉換

```bash
# DOCX 轉 PDF
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "document.docx=@document.docx" \
  -F 'instructions={"parts":[{"file":"document.docx"}]}' \
  -o output.pdf

# PDF 轉 DOCX
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "document.pdf=@document.pdf" \
  -F 'instructions={"parts":[{"file":"document.pdf"}],"output":{"type":"docx"}}' \
  -o output.docx
```

### OCR 辨識

```bash
# OCR 轉可搜尋 PDF（支援 100+ 語言）
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "scanned.pdf=@scanned.pdf" \
  -F 'instructions={"parts":[{"file":"scanned.pdf"}],"actions":[{"type":"ocr","language":"english"}]}' \
  -o searchable.pdf
```

### PII 遮蔽

```bash
# 遮蔽社會安全碼與電子郵件
curl -X POST https://api.nutrient.io/build \
  -H "Authorization: Bearer $NUTRIENT_API_KEY" \
  -F "document.pdf=@document.pdf" \
  -F 'instructions={"parts":[{"file":"document.pdf"}],"actions":[{"type":"redaction","strategy":"preset","strategyOptions":{"preset":"social-security-number"}},{"type":"redaction","strategy":"preset","strategyOptions":{"preset":"email-address"}}]}' \
  -o redacted.pdf
```

### MCP Server 整合（替代方案）

```json
{
  "mcpServers": {
    "nutrient-dws": {
      "command": "npx",
      "args": ["-y", "@nutrient-sdk/dws-mcp-server"],
      "env": {
        "NUTRIENT_DWS_API_KEY": "YOUR_API_KEY",
        "SANDBOX_PATH": "/path/to/working/directory"
      }
    }
  }
}
```
