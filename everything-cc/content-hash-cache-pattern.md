# Content Hash Cache Pattern

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:content-hash-cache-pattern`

## 描述功能

使用 SHA-256 內容雜湊值作為快取鍵，快取昂貴的檔案處理結果（PDF 解析、文字提取、圖片分析）。與基於路徑的快取不同，此方法在檔案移動/重命名時仍能命中快取，且在內容變更時自動失效。使用 Python 實作，採用服務層分離（Service Layer Separation）的設計。

## 設計理念

核心設計決策：
- **雜湊內容，不雜湊路徑**：路徑會改變，內容的同一性（identity）不會
- **`{hash}.json` 檔案命名**：O(1) 查找，不需要索引檔案
- **服務層包裝（Service Layer Wrapper）**：處理函式保持純粹，快取是獨立的關注點（SRP 原則）
- **損壞視為快取未命中**：優雅降級，下次執行時重新處理，絕不崩潰

分塊讀取（64KB 一次）雜湊大型檔案，避免將整個檔案載入記憶體。

## 使用情境

- 建立檔案處理管道（PDF、圖片、文字提取）
- 處理成本高且相同檔案會重複處理
- 需要 `--cache/--no-cache` CLI 選項
- 想為現有純函式加入快取，而不修改它們

## 使用範例

**1. 計算檔案雜湊（SHA-256）：**

```python
import hashlib
from pathlib import Path

def compute_file_hash(path: Path) -> str:
    """SHA-256 of file contents (chunked for large files)."""
    sha256 = hashlib.sha256()
    with open(path, "rb") as f:
        while True:
            chunk = f.read(65536)  # 64KB chunks
            if not chunk:
                break
            sha256.update(chunk)
    return sha256.hexdigest()
```

**2. 快取條目（凍結 dataclass）：**

```python
from dataclasses import dataclass

@dataclass(frozen=True, slots=True)
class CacheEntry:
    file_hash: str
    source_path: str
    document: ExtractedDocument  # 快取的結果
```

**3. 服務層包裝（SRP：處理函式不知道快取的存在）：**

```python
def extract_with_cache(
    file_path: Path,
    *,
    cache_enabled: bool = True,
    cache_dir: Path = Path(".cache"),
) -> ExtractedDocument:
    if not cache_enabled:
        return extract_text(file_path)  # 純函式，不知道快取

    file_hash = compute_file_hash(file_path)
    
    # 查快取
    cached = read_cache(cache_dir, file_hash)
    if cached is not None:
        logger.info("Cache hit: %s (hash=%s)", file_path.name, file_hash[:12])
        return cached.document
    
    # 快取未命中 → 處理 → 儲存
    doc = extract_text(file_path)
    entry = CacheEntry(file_hash=file_hash, source_path=str(file_path), document=doc)
    write_cache(cache_dir, entry)
    return doc
```

**設計決策總結：**

| 決策 | 理由 |
|------|------|
| SHA-256 內容雜湊 | 路徑無關，內容變更自動失效 |
| `{hash}.json` 命名 | O(1) 查找，不需索引檔案 |
| 服務層包裝 | SRP：提取函式保持純粹 |
| 損壞回傳 `None` | 優雅降級，下次重新處理 |

**反面模式（應避免）：**

```python
# 錯誤：路徑快取（檔案移動時失效）
cache = {"/path/to/file.pdf": result}

# 錯誤：在處理函式內加快取邏輯（SRP 違反）
def extract_text(path, *, cache_enabled=False, cache_dir=None):
    if cache_enabled:  # 這個函式現在有兩個職責
        ...

# 錯誤：對複雜巢狀型別使用 dataclasses.asdict()
# （改用手動序列化）
```

**不適用情境：**
- 必須即時的資料（即時 feeds）
- 快取條目極大時（改用串流）
- 結果依賴內容以外的參數（如不同的提取設定）
