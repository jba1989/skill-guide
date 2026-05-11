# Cosmos + dbt Core 整合

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:cosmos-dbt-core`

## 描述功能

使用 Astronomer Cosmos 將 dbt Core 專案轉換為 Airflow DAG 或 TaskGroup。提供完整的設定指引，涵蓋專案設定（ProjectConfig）、解析策略（RenderConfig）、執行模式（ExecutionConfig）和資料倉儲連線（ProfileConfig）。

支援兩種 DAG 組合方式：
- **DbtDag**：獨立的 dbt DAG
- **DbtTaskGroup**：嵌入在現有 DAG 中的 dbt 任務群組

**適用版本：** Cosmos 1.11+、Airflow 3.x（含 Airflow 2.x 相容性說明）

## 設計理念

- **設定模組化**：ProjectConfig、RenderConfig、ExecutionConfig、ProfileConfig 各自獨立，可組合使用
- **最簡設定原則**：優先選擇最符合使用者限制的最簡單設定方案
- **執行模式多樣**：從最快的 WATCHER 到最隔離的 KUBERNETES，根據需求和環境選擇
- **安全第一**：連線憑證必須透過 Airflow Connections 或環境變數管理，絕不明文寫入程式碼

## 使用情境

- 想在 Airflow 中排程和監控 dbt 模型執行
- 需要將 dbt 轉換與其他 Airflow 任務（如資料擷取、通知）整合
- 要在 Airflow UI 中看到每個 dbt 模型的執行狀態
- 需要根據 dbt 模型執行結果觸發下游任務

## 使用範例

### 完整 DbtDag 設定範例（Snowflake）

```python
from cosmos import DbtDag, ProjectConfig, ProfileConfig, ExecutionConfig, RenderConfig
from cosmos.profiles import SnowflakeUserPasswordProfileMapping
from pendulum import datetime

# 1. 專案設定
_project_config = ProjectConfig(
    dbt_project_path="/usr/local/airflow/dbt/my_project",
)

# 2. 資料倉儲連線（使用 Airflow Connection）
_profile_config = ProfileConfig(
    profile_name="default",
    target_name="dev",
    profile_mapping=SnowflakeUserPasswordProfileMapping(
        conn_id="snowflake_default",
        profile_args={"schema": "my_schema"},
    ),
)

# 3. 執行模式
_execution_config = ExecutionConfig()  # 預設：WATCHER

# 4. 解析策略
_render_config = RenderConfig()  # 預設：automatic

# 5. 組合 DAG
my_cosmos_dag = DbtDag(
    dag_id="my_cosmos_dag",
    project_config=_project_config,
    profile_config=_profile_config,
    execution_config=_execution_config,
    render_config=_render_config,
    start_date=datetime(2025, 1, 1),
    schedule="@daily",
)
```

### 嵌入現有 DAG（DbtTaskGroup）

```python
from airflow.sdk import dag, task
from airflow.models.baseoperator import chain
from cosmos import DbtTaskGroup, ProjectConfig, ProfileConfig, ExecutionConfig

@dag(start_date=datetime(2025, 1, 1), schedule="@daily")
def my_dag():
    @task
    def pre_dbt():
        return "extract_complete"

    dbt = DbtTaskGroup(
        group_id="dbt_project",
        project_config=ProjectConfig(dbt_project_path="/usr/local/airflow/dbt/my_project"),
        profile_config=ProfileConfig(profile_name="default", target_name="dev"),
        execution_config=ExecutionConfig(),
    )

    @task
    def post_dbt():
        # 後續通知或清理邏輯
        pass

    chain(pre_dbt(), dbt, post_dbt())

my_dag()
```

### 解析策略選擇

| 解析模式 | 適用情境 | 必要條件 |
|---------|---------|---------|
| `dbt_manifest` | 大型專案、最快解析 | `manifest_path` |
| `dbt_ls` | 複雜選擇器、需要 dbt 原生選擇 | dbt 已安裝 |
| `dbt_ls_file` | 不重新執行 dbt_ls 的快取版本 | `dbt_ls_path` |
| `automatic`（預設）| 簡單設定，讓 Cosmos 自動選擇 | 無 |

### 執行模式選擇

| 執行模式 | 適用情境 |
|---------|---------|
| `WATCHER` | 最快，單一 `dbt build` 可見性 |
| `LOCAL` + `DBT_RUNNER` | dbt 與 Airflow 在同一 Python 環境 |
| `LOCAL` + `SUBPROCESS` | dbt 在隔離的 Python 環境 |
| `AIRFLOW_ASYNC` | BigQuery 長時間轉換 |
| `KUBERNETES` | Airflow 與 dbt 完全隔離 |
| `VIRTUALENV` | 無法修改映像檔時的備選方案 |

### Airflow 2.x vs 3.x 匯入差異

| Airflow 3.x | Airflow 2.x |
|-------------|-------------|
| `from airflow.sdk import dag, task` | `from airflow.decorators import dag, task` |
| `from airflow.sdk import chain` | `from airflow.models.baseoperator import chain` |

## 相關技術

- Astronomer Cosmos（`astronomer-cosmos`）
- dbt Core（資料轉換框架）
- Apache Airflow（工作流程編排）
- Snowflake、BigQuery、Redshift、Databricks（支援的資料倉儲）
- Pydantic（設定驗證）
- `SnowflakeUserPasswordProfileMapping` 及其他 Profile Mapping 類別
- 相關技能：`cosmos-dbt-fusion`（dbt Fusion 版本）、`authoring-dags`、`testing-dags`
