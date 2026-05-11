# 標注任務資料血緣

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:annotating-task-lineage`

## 描述功能

使用 `inlets`（輸入資料集）和 `outlets`（輸出資料集）為 Airflow 任務手動標注資料血緣（Data Lineage）。適用於沒有內建 OpenLineage 擷取器的操作員，提供快速的資料表層級血緣追蹤能力。

在 Astronomer Astro 平台上，標注的血緣會顯示在 Astro UI 的 Lineage 分頁，提供跨 DAG 和跨部署的全組織血緣視圖。

## 設計理念

- **最低優先權後備**：Inlets/Outlets 是 OpenLineage 血緣擷取的最後手段。優先順序為：自訂擷取器 > OpenLineage 方法 > Hook 層血緣 > Inlets/Outlets
- **簡單快速**：不需要額外的程式碼，直接在運算子參數中指定輸入輸出資料集
- **命名輔助工具**：使用 OpenLineage 命名輔助工具（Naming Helpers）確保跨平台的一致命名
- **單側標注有效**：只有 inlet 或只有 outlet 的標注也是有價值的，鼓勵盡量標注

## 使用情境

- 操作員沒有內建的 OpenLineage 擷取器支援
- 只需要資料表層級（非欄位層級）的血緣資訊
- 快速為現有 DAG 加入血緣可見性
- 使用 BashOperator、PythonOperator 等通用操作員時

**不適用於：**
- 需要欄位層級血緣（應使用 OpenLineage 方法或自訂擷取器）
- 操作員已有 `get_openlineage_facets_on_*` 方法（應修改該方法）
- 可延遲（Deferrable）操作員（動態設定的 inlets/outlets 會在延遲時遺失）

## 使用範例

### 基本用法

```python
from airflow import DAG
from airflow.operators.bash import BashOperator
from openlineage.client.event_v2 import Dataset
import pendulum

# 定義血緣資料集
source_table = Dataset(
    namespace="snowflake://account.snowflakecomputing.com",
    name="raw.orders",
)
target_table = Dataset(
    namespace="snowflake://account.snowflakecomputing.com",
    name="staging.orders_clean",
)

with DAG(dag_id="etl_with_lineage", start_date=pendulum.datetime(2024, 1, 1)):
    transform = BashOperator(
        task_id="transform_orders",
        bash_command="echo 'transforming...'",
        inlets=[source_table],   # 此任務讀取的資料集
        outlets=[target_table],  # 此任務寫入的資料集
    )
```

### 使用命名輔助工具（確保一致命名）

```python
from openlineage.client.event_v2 import Dataset
from openlineage.client.naming.snowflake import SnowflakeDatasetNaming

def snowflake_dataset(schema: str, table: str) -> Dataset:
    naming = SnowflakeDatasetNaming(
        account_identifier="mycompany",
        database="analytics",
        schema=schema,
        table=table,
    )
    return Dataset(namespace=naming.get_namespace(), name=naming.get_name())

# 使用
source = snowflake_dataset("raw", "orders")
target = snowflake_dataset("staging", "orders_clean")
```

### 在自訂操作員中實作 OpenLineage 方法（推薦做法）

```python
from airflow.models import BaseOperator
from airflow.providers.openlineage.extractors import OperatorLineage

class MyCustomOperator(BaseOperator):
    def execute(self, context):
        pass  # 實際工作邏輯

    def get_openlineage_facets_on_complete(self, task_instance):
        from openlineage.client.event_v2 import Dataset
        return OperatorLineage(
            inputs=[Dataset(namespace="warehouse://db", name=self.source_table)],
            outputs=[Dataset(namespace="warehouse://db", name=self.target_table)],
        )
```

## 相關技術

- OpenLineage（開放血緣標準）
- `openlineage-python`（Python 客戶端）
- OpenLineage 命名輔助工具（Snowflake、BigQuery、S3、PostgreSQL）
- Airflow Assets（Airflow 3+）/ Airflow Datasets（Airflow 2.4+）
- Astronomer Astro Lineage Tab（血緣視覺化）
- 相關技能：`creating-openlineage-extractors`（欄位層級血緣）、`tracing-upstream-lineage`、`tracing-downstream-lineage`
