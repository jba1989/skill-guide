# /python-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/python-review`

## 描述功能

呼叫 **python-reviewer** agent，對 Python 程式碼進行全面審查，涵蓋 PEP 8 合規性、型別提示、安全漏洞與 Pythonic 慣用寫法。自動執行靜態分析工具並生成嚴重性分級報告。

## 設計理念

Python 有其特有的最佳實踐（PEP 8、型別提示、內容管理器等），常見安全問題（SQL 注入、unsafe eval 等）也有特定的 Python 寫法。本指令整合多個 Python 生態的靜態分析工具，提供一致且全面的審查標準，不只看語法，更深入檢查安全性與 Pythonic 程式碼風格。

**審查嚴重性等級：**
- **CRITICAL（必修）**：SQL/命令注入、unsafe eval/exec、硬編碼憑證、裸 except 子句
- **HIGH（應修）**：缺少公開函式型別提示、可變預設引數、靜默吞噬例外、未使用 context manager
- **MEDIUM（考慮）**：PEP 8 違規、缺少 docstring、print 取代 logging、魔術數字

## 使用情境

- 撰寫或修改 Python 程式碼後
- 提交 Python 變更前
- 審查包含 Python 程式碼的 Pull Request
- 加入新的 Python 程式碼庫時了解其規範

## 使用範例

```bash
# 審查所有修改的 Python 檔案
/python-review

# 特定框架會有額外檢查
# Django：N+1 查詢、缺少 migration、缺少 transaction.atomic()
# FastAPI：CORS 設定、Pydantic 驗證、async/await 正確性
# Flask：context 管理、Blueprint 組織
```

**自動執行的工具：**
```bash
mypy .               # 型別檢查
ruff check .         # Lint 與格式
black --check .      # 格式一致性
isort --check-only . # import 排序
bandit -r .          # 安全掃描
pip-audit            # 依賴套件漏洞
pytest --cov         # 測試覆蓋率
```

**核准標準：**
| 狀態 | 條件 |
|------|------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 只有 MEDIUM 問題（謹慎合併） |
| 封鎖 | 存在 CRITICAL 或 HIGH 問題 |
