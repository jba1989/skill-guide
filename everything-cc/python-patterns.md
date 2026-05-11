# Python 開發模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:python-patterns`

## 描述功能

提供 Python 的慣用語法、PEP 8 標準、型別提示（Type Hints）和最佳實踐，用於建構穩固、高效且易於維護的 Python 應用程式。涵蓋型別標注、錯誤處理、Context Manager、推導式、資料類別、裝飾器、並發模式和套件組織。

## 設計理念

- 可讀性優先（Readability Counts）— 程式碼應明確且易於理解
- 明確優於隱含（Explicit is Better Than Implicit）
- EAFP（Easier to Ask Forgiveness Than Permission）— 優先使用例外處理而非先檢查條件
- 善用 Python 型別提示增強程式碼可維護性和 IDE 支援

## 使用情境

- 撰寫新 Python 程式碼
- 審查 Python 程式碼
- 重構現有 Python 程式碼
- 設計 Python 套件/模組

## 使用範例

### 型別提示（Python 3.9+）

```python
# 使用內建型別（3.9+）
def process_items(items: list[str]) -> dict[str, int]:
    return {item: len(item) for item in items}

# Protocol 鴨子型別
from typing import Protocol

class Renderable(Protocol):
    def render(self) -> str:
        """Render the object to a string."""

def render_all(items: list[Renderable]) -> str:
    return "\n".join(item.render() for item in items)
```

### 錯誤處理

```python
# 好：捕獲特定例外
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except FileNotFoundError as e:
        raise ConfigError(f"Config file not found: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"Invalid JSON in config: {path}") from e

# 壞：裸 except（靜默失敗）
def load_config(path: str) -> Config:
    try:
        with open(path) as f:
            return Config.from_json(f.read())
    except:
        return None  # 不要這樣做！
```

### 資料類別

```python
from dataclasses import dataclass, field
from datetime import datetime

@dataclass
class User:
    id: str
    name: str
    email: str
    created_at: datetime = field(default_factory=datetime.now)
    is_active: bool = True

    def __post_init__(self):
        if "@" not in self.email:
            raise ValueError(f"Invalid email: {self.email}")
```

### 生成器用於大資料

```python
# 好：逐行產生（節省記憶體）
def read_large_file(path: str) -> Iterator[str]:
    with open(path) as f:
        for line in f:
            yield line.strip()

# 壞：全部讀入記憶體
def read_large_file(path: str) -> list[str]:
    with open(path) as f:
        return [line.strip() for line in f]
```

### 要避免的反模式

```python
# 壞：可變預設參數
def append_to(item, items=[]):   # 危險！
    items.append(item)
    return items

# 好：使用 None 並建立新列表
def append_to(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

# 壞：使用 type() 檢查型別
if type(obj) == list:  # 錯誤

# 好：使用 isinstance
if isinstance(obj, list):  # 正確

# 壞：與 None 比較用 ==
if value == None:  # 錯誤

# 好：用 is
if value is None:  # 正確
```

### 工具整合

```bash
black .          # 格式化
isort .          # 排序 import
ruff check .     # Linting
mypy .           # 型別檢查
pytest --cov=mypackage --cov-report=html  # 測試覆蓋率
bandit -r .      # 安全掃描
```
