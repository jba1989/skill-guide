# 建立 OpenLineage 自訂擷取器

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:creating-openlineage-extractors`

## 描述功能

協助為不支援 OpenLineage 的 Airflow 操作員建立自訂血緣擷取器（Extractors），或為已有的自訂操作員新增 OpenLineage 方法。支援欄位層級血緣、複雜擷取邏輯，以及從第三方操作員取得血緣資訊。

提供兩種實作方式：
1. **OpenLineage 方法**（推薦）：直接在自訂操作員上新增方法
2. **自訂擷取器**：為無法修改的第三方操作員撰寫外部擷取器

## 設計理念

- **方法優先於擷取器**：若能修改操作員，優先使用 OpenLineage 方法（`get_openlineage_facets_on_*`），比自訂擷取器更易維護
- **惰性匯入**：OpenLineage 相關的 import 應在方法內部執行，避免循環匯入問題
- **優先順序明確**：自訂擷取器 > OpenLineage 方法 > Hook 層血緣 > Inlets/Outlets
- **Astro 自動整合**：部署到 Astronomer Astro 的擷取器會自動被識別，並在 Lineage 分頁顯示

## 使用情境

- 使用了沒有內建 OpenLineage 支援的第三方操作員
- 需要欄位層級（Column-level）的血緣資訊
- 操作員的輸出在執行時才能確定（動態血緣）
- 需要在血緣中包含 SQL 查詢內容等執行時期資訊

## 使用範例

### 方法一：在自訂操作員中加入 OpenLineage 方法（推薦）

```python
from airflow.models import BaseOperator

class MyCustomOperator(BaseOperator):
    def __init__(self, source_table: str, target_table: str, **kwargs):
        super().__init__(**kwargs)
        self.source_table = source_table
        self.target_table = target_table
        self._rows_processed = 0

    def execute(self, context):
        # 實際工作邏輯
        self._rows_processed = self._process_data()
        return self._rows_processed

    def get_openlineage_facets_on_start(self):
        """任務開始時呼叫，回傳已知的輸入輸出。"""
        from openlineage.client.event_v2 import Dataset
        from airflow.providers.openlineage.extractors import OperatorLineage

        return OperatorLineage(
            inputs=[Dataset(namespace="postgres://db", name=self.source_table)],
            outputs=[Dataset(namespace="postgres://db", name=self.target_table)],
        )

    def get_openlineage_facets_on_complete(self, task_instance):
        """任務成功後呼叫，可加入執行時期統計資訊。"""
        from openlineage.client.event_v2 import Dataset
        from openlineage.client.facet_v2 import output_statistics_output_dataset
        from airflow.providers.openlineage.extractors import OperatorLineage

        return OperatorLineage(
            inputs=[Dataset(namespace="postgres://db", name=self.source_table)],
            outputs=[
                Dataset(
                    namespace="postgres://db",
                    name=self.target_table,
                    facets={
                        "outputStatistics": output_statistics_output_dataset.OutputStatisticsOutputDatasetFacet(
                            rowCount=self._rows_processed
                        )
                    },
                )
            ],
        )
```

### 方法二：為第三方操作員建立自訂擷取器

```python
from airflow.providers.openlineage.extractors.base import BaseExtractor, OperatorLineage
from openlineage.client.event_v2 import Dataset

class S3ToSnowflakeExtractor(BaseExtractor):
    """為 S3ToSnowflakeOperator 提供血緣資訊。"""

    @classmethod
    def get_operator_classnames(cls) -> list[str]:
        return ["S3ToSnowflakeOperator"]

    def _execute_extraction(self) -> OperatorLineage | None:
        """操作員執行前呼叫，回傳靜態已知的血緣。"""
        return OperatorLineage(
            inputs=[
                Dataset(
                    namespace=f"s3://{self.operator.s3_bucket}",
                    name=self.operator.s3_key,
                )
            ],
            outputs=[
                Dataset(
                    namespace="snowflake://myaccount.snowflakecomputing.com",
                    name=f"{self.operator.schema}.{self.operator.table}",
                )
            ],
        )

    def extract_on_complete(self, task_instance) -> OperatorLineage | None:
        """操作員執行成功後呼叫，可加入執行時期資訊。"""
        return None  # 此例不需要額外的完成後資訊
```

### 註冊自訂擷取器

透過環境變數：

```bash
AIRFLOW__OPENLINEAGE__EXTRACTORS='mypackage.extractors.S3ToSnowflakeExtractor;mypackage.extractors.AnotherExtractor'
```

透過 `airflow.cfg`：

```ini
[openlineage]
extractors = mypackage.extractors.S3ToSnowflakeExtractor
```

### 單元測試擷取器

```python
import pytest
from unittest.mock import MagicMock
from mypackage.extractors import S3ToSnowflakeExtractor

def test_s3_to_snowflake_extractor():
    operator = MagicMock()
    operator.s3_bucket = "my-bucket"
    operator.s3_key = "data/orders.parquet"
    operator.schema = "staging"
    operator.table = "orders"

    extractor = S3ToSnowflakeExtractor(operator)
    lineage = extractor._execute_extraction()

    assert len(lineage.inputs) == 1
    assert "my-bucket" in lineage.inputs[0].namespace
    assert len(lineage.outputs) == 1
    assert "orders" in lineage.outputs[0].name
```

### 常見錯誤

```python
# 錯誤：頂層匯入可能導致循環匯入
from openlineage.client.event_v2 import Dataset  # 不要這樣做

# 正確：在方法內部匯入
def _execute_extraction(self):
    from openlineage.client.event_v2 import Dataset  # 正確
    ...

# 錯誤：未處理 None 值
def _execute_extraction(self):
    return OperatorLineage(inputs=[Dataset(..., name=self.operator.source)])  # 若 source 為 None 會出錯

# 正確：加入 None 檢查
def _execute_extraction(self):
    if not self.operator.source_table:
        return None
    ...
```

## 相關技術

- OpenLineage（開放血緣標準）
- `apache-airflow-providers-openlineage`（Airflow OpenLineage 提供者）
- `openlineage-python`（OpenLineage Python 客戶端）
- `BaseExtractor`（自訂擷取器基礎類別）
- `OperatorLineage`（血緣資料結構）
- `sqlglot`（SQL 解析，用於 SQL 操作員血緣）
- Astronomer Astro（自動整合和視覺化血緣）
- 相關技能：`annotating-task-lineage`（簡單的 Inlets/Outlets 標注）、`tracing-upstream-lineage`、`tracing-downstream-lineage`
