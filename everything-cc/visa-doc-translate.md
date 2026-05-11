# 簽證文件翻譯

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:visa-doc-translate`

## 描述功能

將簽證申請文件（圖片）翻譯成英文，並建立包含原文和翻譯的雙語 PDF。支援 HEIC 格式轉換、EXIF 方向自動旋轉、多種 OCR 方法（macOS Vision 框架、EasyOCR、Tesseract），以及使用 PIL 和 reportlab 生成專業格式的 PDF。

## 設計理念

- **自動執行，無需逐步確認**：提供圖片路徑後自動完成所有步驟
- 嘗試多種 OCR 方法（按優先順序）以確保最佳識別率
- 翻譯保持原文件結構，使用適合簽證申請的專業術語
- 輸出 PDF 第 1 頁為原文圖片，第 2 頁為英文翻譯

## 使用情境

- 為澳洲、美國、加拿大、英國等需要翻譯文件的國家準備簽證申請材料
- 翻譯銀行存款證明、收入證明、在職證明、退休證明等
- 將中文（或其他語言）官方文件轉換為英文 PDF

## 使用範例

### 基本使用

```bash
/visa-doc-translate RetirementCertificate.PNG
/visa-doc-translate BankStatement.HEIC
/visa-doc-translate EmploymentLetter.jpg
```

### 技能自動執行的步驟

1. **圖片轉換**：若為 HEIC 格式，自動轉換為 PNG
   ```bash
   sips -s format png input.HEIC --out output.PNG
   ```

2. **圖片旋轉**：根據 EXIF 方向資料自動旋轉
   - EXIF 方向 6 → 逆時針旋轉 90 度

3. **OCR 文字擷取**（按優先順序嘗試）：
   - macOS Vision 框架（macOS 首選）
   - EasyOCR（跨平台，無需 Tesseract）
   - Tesseract OCR（若已安裝）

4. **翻譯**：
   - 專業翻譯所有文字內容為英文
   - 保持原文件結構和格式
   - 中文姓名使用拼音格式（例如：WU Zhengye）
   - 精確保留所有數字、日期和金額

5. **PDF 生成**：建立 `<原始檔名>_Translated.pdf`
   - 第 1 頁：原始文件圖片（A4 頁面置中縮放）
   - 第 2 頁：英文翻譯（專業格式，標題置中加粗）
   - 頁尾：「This is a certified English translation of the original document」

### 所需 Python 套件

```bash
pip install pillow reportlab
pip install easyocr                              # 跨平台 OCR
pip install pyobjc-framework-Vision              # macOS Vision（macOS 專用）
```

### 支援的文件類型

- 銀行存款證明（存款证明）
- 收入證明（收入证明）
- 在職證明（在职证明）
- 退休證明（退休证明）
- 房產證明（房产证明）
- 營業執照（营业执照）
- 身份證和護照
- 其他官方文件
