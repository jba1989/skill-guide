# Python 測試模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:python-testing`

## 描述功能

提供完整的 Python 應用程式測試策略，使用 pytest、TDD 方法論、Fixture、Mocking、參數化測試（Parametrize）和覆蓋率要求。

## 設計理念

- 遵循 TDD 循環：RED（寫失敗測試）→ GREEN（最小化實作）→ REFACTOR（改善）
- 目標覆蓋率 80% 以上，關鍵路徑需達 100%
- 每個測試應驗證單一行為
- Mock 外部依賴，保持測試快速和獨立

## 使用情境

- 撰寫新 Python 程式碼（遵循 TDD）
- 為 Python 專案設計測試套件
- 審查 Python 測試覆蓋率
- 建立測試基礎架構

## 使用範例

### TDD 基礎流程

```python
# 步驟 1：RED — 寫失敗測試
def test_add_numbers():
    result = add(2, 3)
    assert result == 5

# 步驟 2：GREEN — 最小化實作
def add(a, b):
    return a + b

# 步驟 3：REFACTOR — 改善程式碼

# 執行覆蓋率報告
# pytest --cov=mypackage --cov-report=html
```

### Fixture 基礎

```python
import pytest

@pytest.fixture
def database():
    """含 setup 和 teardown 的 Fixture"""
    db = Database(":memory:")
    db.create_tables()
    yield db  # 提供給測試使用
    db.close()  # 測試結束後清理

def test_database_query(database):
    result = database.query("SELECT * FROM users")
    assert len(result) > 0
```

### 參數化測試

```python
@pytest.mark.parametrize("input,expected", [
    ("hello", "HELLO"),
    ("world", "WORLD"),
    ("PyThOn", "PYTHON"),
])
def test_uppercase(input, expected):
    assert input.upper() == expected
```

### Mocking

```python
from unittest.mock import patch

@patch("mypackage.external_api_call")
def test_with_mock(api_call_mock):
    api_call_mock.return_value = {"status": "success"}
    result = my_function()
    api_call_mock.assert_called_once()
    assert result["status"] == "success"
```

### 例外測試

```python
def test_divide_by_zero():
    with pytest.raises(ZeroDivisionError):
        divide(10, 0)

def test_custom_exception():
    with pytest.raises(ValueError, match="invalid input"):
        validate_input("invalid")
```

### 非同步測試

```python
import pytest

@pytest.mark.asyncio
async def test_async_function():
    result = await async_add(2, 3)
    assert result == 5
```

### pytest 常用指令

```bash
pytest                         # 執行所有測試
pytest tests/test_utils.py     # 執行特定檔案
pytest -v                      # 詳細輸出
pytest --cov=mypackage         # 覆蓋率報告
pytest -m "not slow"           # 跳過慢速測試
pytest -x                      # 第一個失敗就停止
pytest --lf                    # 只執行上次失敗的測試
pytest -k "test_user"          # 依模式過濾
pytest --pdb                   # 失敗時進入除錯模式
```

### pytest.ini 設定

```ini
[pytest]
testpaths = tests
addopts =
    --strict-markers
    --cov=mypackage
    --cov-report=term-missing
markers =
    slow: marks tests as slow
    integration: marks tests as integration tests
    unit: marks tests as unit tests
```
