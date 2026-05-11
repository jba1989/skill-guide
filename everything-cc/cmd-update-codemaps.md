# /update-codemaps 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/update-codemaps`

## 描述功能

分析程式碼庫結構，生成或更新精簡的架構文件（codemaps）。這些文件優化為 AI 上下文消費用途，每個 codemap 保持在 1000 tokens 以內，讓 Claude 能快速掌握系統架構而不消耗過多上下文。

## 設計理念

AI 輔助開發的最大挑戰之一是讓 Claude 快速了解大型程式碼庫的架構，而不需要讀取所有檔案。Codemaps 採用「精簡優先」的設計：
- 使用 ASCII 圖表取代冗長描述
- 只記錄路由路徑和函式簽名，不貼完整程式碼
- 加入新鮮度標頭（生成時間、掃描檔案數、token 估算）
- 超過 30% 的差異才提示用戶確認，避免誤覆蓋

## 使用情境

- 大型功能新增或重構完成後更新架構文件
- 讓 Claude 在新 session 快速了解系統架構
- 定期維護架構文件，避免文件過時
- 為新進成員提供架構概覽

## 使用範例

```bash
# 分析並更新所有 codemaps
/update-codemaps
```

**生成的 codemaps 結構：**
```
docs/CODEMAPS/（或 .reports/codemaps/）
├── architecture.md   # 高層系統圖、服務邊界、資料流
├── backend.md        # API 路由、中間件鏈、service → repository 對應
├── frontend.md       # 頁面樹、元件層次、狀態管理流程
├── data.md           # 資料庫表格、關聯、migration 歷史
└── dependencies.md   # 外部服務、第三方整合、共用函式庫
```

**Codemap 格式範例（精簡風格）：**
```markdown
<!-- Generated: 2026-05-11 | Files scanned: 142 | Token estimate: ~800 -->

# Backend Architecture

## Routes
POST /api/users → UserController.create → UserService.create → UserRepo.insert
GET  /api/users/:id → UserController.get → UserService.findById → UserRepo.findById

## Key Files
src/services/user.ts (business logic, 120 lines)
src/repos/user.ts (database access, 80 lines)
```

**差異偵測規則：**
- 變動 ≤ 30%：直接原地更新
- 變動 > 30%：顯示差異後請用戶確認再覆寫

同時輸出分析報告至 `.reports/codemap-diff.txt`，記錄新增/移除/修改的檔案和過時警告（90 天以上未更新）。
