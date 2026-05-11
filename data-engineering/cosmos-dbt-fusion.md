# Cosmos + dbt Fusion 整合

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:cosmos-dbt-fusion`

## 描述功能

使用 Astronomer Cosmos 1.11+ 整合 dbt Fusion 專案，在 Airflow 中執行 dbt Fusion 管道。dbt Fusion 是 dbt Labs 開發的新一代 dbt 引擎，以二進位執行檔（非 Python 套件）形式提供。

**重要限制：**
- 僅支援 **Snowflake、Databricks、BigQuery、Redshift**（預覽階段）
- 不支援 `AIRFLOW_ASYNC` 執行模式
- 不支援 `VIRTUALENV` 執行模式（Fusion 是二進位檔，非 Python 套件）
- 必須使用 Cosmos ≥ 1.11.0

## 設計理念

- **二進位執行**：dbt Fusion 不是 Python 套件，必須單獨安裝執行檔，並透過 `dbt_executable_path` 指向正確路徑
- **LOCAL 模式唯一**：Fusion 與 Cosmos 整合時僅支援 `ExecutionMode.LOCAL`，搭配 `InvocationMode.SUBPROCESS`
- **設定與 dbt Core 相似**：除了 ExecutionConfig 以外，其他設定（ProjectConfig、ProfileConfig、RenderConfig）與 dbt Core 版本相同

## 使用情境

- 已採用 dbt Fusion 引擎的專案需要 Airflow 排程
- 希望在 Snowflake 或 Databricks 上使用最新的 dbt 技術
- 從 dbt Core 遷移到 dbt Fusion 但維持 Airflow 作為編排工具

## 使用範例

### Step 1：確認 Cosmos 版本

```bash
# 確認版本 >= 1.11.0
pip show astronomer-cosmos

# 安裝或升級
pip install "astronomer-cosmos>=1.11.0"
```

### Step 2：安裝 dbt Fusion 二進位檔

在 Dockerfile 中安裝（以 Astro Runtime 為例）：

```dockerfile
USER root
RUN apt-get update && apt-get install -y curl
ENV SHELL=/bin/bash
RUN curl -fsSL https://public.cdn.getdbt.com/fs/install/install.sh | sh -s -- --update
USER astro
```

確認安裝路徑（常見路徑）：
- Astro Runtime：`/home/astro/.local/bin/dbt`
- 系統全域：`/usr/local/bin/dbt`

### Step 3：完整 DbtDag 設定（Snowflake + Fusion）

```python
from cosmos import DbtDag, ProjectConfig, ProfileConfig, ExecutionConfig, RenderConfig
from cosmos.constants import InvocationMode
from cosmos.profiles import SnowflakeUserPasswordProfileMapping
from pendulum import datetime

_project_config = ProjectConfig(
    dbt_project_path="/usr/local/airflow/dbt/my_project",
)

_profile_config = ProfileConfig(
    profile_name="default",
    target_name="dev",
    profile_mapping=SnowflakeUserPasswordProfileMapping(
        conn_id="snowflake_default",
    ),
)

# 關鍵：指向 Fusion 二進位檔路徑
_execution_config = ExecutionConfig(
    invocation_mode=InvocationMode.SUBPROCESS,
    dbt_executable_path="/home/astro/.local/bin/dbt",  # 必填
    # execution_mode 預設為 LOCAL，不需要更改
)

_render_config = RenderConfig()

my_fusion_dag = DbtDag(
    dag_id="my_fusion_cosmos_dag",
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

_project_config = ProjectConfig(dbt_project_path="/usr/local/airflow/dbt/my_project")
_profile_config = ProfileConfig(profile_name="default", target_name="dev")
_execution_config = ExecutionConfig(dbt_executable_path="/home/astro/.local/bin/dbt")

@dag(start_date=datetime(2025, 1, 1), schedule="@daily")
def my_dag():
    @task
    def pre_dbt():
        return "some_value"

    dbt = DbtTaskGroup(
        group_id="dbt_fusion_project",
        project_config=_project_config,
        profile_config=_profile_config,
        execution_config=_execution_config,
    )

    @task
    def post_dbt():
        pass

    chain(pre_dbt(), dbt, post_dbt())

my_dag()
```

### 故障排查

若 dbt Core 在啟用 Fusion 後出現回歸問題：

```bash
AIRFLOW__COSMOS__PRE_DBT_FUSION=1
```

### 上線前驗證清單

- [ ] Cosmos 版本 >= 1.11.0
- [ ] Fusion 二進位檔已安裝且路徑正確，`dbt --version` 可正常執行
- [ ] 資料倉儲為支援的類型（Snowflake / Databricks / BigQuery / Redshift）
- [ ] 憑證使用 Airflow Connection 或環境變數（不可明文寫入）
- [ ] DAG 在 Airflow UI 中無解析錯誤
- [ ] 至少一個模型的手動執行成功

## 相關技術

- Astronomer Cosmos 1.11+（`astronomer-cosmos`）
- dbt Fusion（dbt Labs 新引擎，二進位執行檔）
- Apache Airflow
- `InvocationMode.SUBPROCESS`（Cosmos 執行模式）
- Snowflake、Databricks、BigQuery、Redshift（支援的資料倉儲）
- Astro Runtime Dockerfile（安裝 Fusion 二進位檔）
- 相關技能：`cosmos-dbt-core`（dbt Core 版本）、`authoring-dags`、`testing-dags`
