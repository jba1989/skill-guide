# /test-coverage 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/test-coverage`

## 描述功能

分析目前的測試覆蓋率，識別覆蓋不足的程式碼，並自動生成缺少的測試，目標是將整體覆蓋率提升至 80% 以上。

## 設計理念

知道「覆蓋率不足」還不夠，更需要知道「具體哪裡不足」並「如何補充」。本指令提供一個完整的循環：測量 → 分析 → 生成 → 驗證，直到達到 80% 目標。

生成測試的優先順序：
1. **Happy path** — 核心功能的正常輸入
2. **錯誤處理** — 無效輸入、缺少資料、網路失敗
3. **邊界條件** — 空陣列、null/undefined、邊界值（0、-1、MAX）
4. **分支覆蓋** — 每個 if/else、switch case、三元運算子

生成的測試遵循專案現有的測試模式（import 方式、斷言函式庫、mock 方式）。

## 使用情境

- 實作新功能後確認測試覆蓋率達標
- 接手遺留程式碼，需要補充測試
- PR 審查前確認覆蓋率符合標準
- 配合 CI 品質門控使用

## 使用範例

```bash
# 分析並補充測試覆蓋率
/test-coverage
```

**自動偵測測試框架：**

| 偵測依據 | 覆蓋率指令 |
|----------|-----------|
| `jest.config.*` / package.json jest | `npx jest --coverage --coverageReporters=json-summary` |
| `vitest.config.*` | `npx vitest run --coverage` |
| `pytest.ini` / pyproject.toml pytest | `pytest --cov=src --cov-report=json` |
| `Cargo.toml` | `cargo llvm-cov --json` |
| `go.mod` | `go test -coverprofile=coverage.out ./...` |

**輸出報告格式：**
```
Coverage Report
──────────────────────────────
File                     Before  After
src/services/auth.ts     45%     88%
src/utils/validation.ts  32%     82%
──────────────────────────────
Overall:                 67%     84%  ✅
```

**相關指令：**
- `/tdd` — 以測試驅動開發方式撰寫程式碼
- `/verify` — 完整驗證循環（含覆蓋率）
