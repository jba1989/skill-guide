# Blueprint：YAML 驅動的 DAG 組合系統

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:blueprint`

## 描述功能

協助使用 Blueprint（`airflow-blueprint` 套件）系統，透過可重用的 Python 模板和 YAML 設定檔組合 Airflow DAG。提供 Pydantic 驗證、版本控制、執行時參數覆蓋等功能，讓非工程師也能透過 YAML 設定來建立標準化的資料管道。

Blueprint 系統包含：
- **Blueprint 類別**：定義可重用的任務群組模板（Python）
- **YAML 設定**：組合 DAG 流程（`*.dag.yaml`）
- **CLI 工具**：列出、描述、驗證、產生 Schema

## 設計理念

- **模板化與標準化**：透過 Pydantic 模型強制驗證設定，防止錯誤的 YAML 設定進入生產
- **非工程師友善**：資料工程師定義模板，分析師或業務人員透過 YAML 即可建立管道
- **最小彈性原則**：Blueprint 適合需要標準化的場景，若需要完整的 Airflow 彈性，應直接撰寫 DAG
- **Jinja2 支援**：YAML 檔案支援 Jinja2 模板，可動態存取環境變數、Airflow 變數和執行時期上下文

## 使用情境

- 需要建立多個相似結構的 ETL 管道（如多個資料來源的相同轉換邏輯）
- 想讓非工程師人員能夠設定和建立資料管道
- 希望強制執行組織標準，確保所有管道遵循相同模式
- 需要版本化管理管道模板，支援向後相容性

## 使用範例

### 安裝與初始化

```bash
# 安裝套件
pip install airflow-blueprint>=0.2.0

# 建立 DAG 載入器
# dags/loader.py
from blueprint import build_all
build_all()
```

### 定義 Blueprint 模板

```python
# dags/templates/my_blueprints.py
from airflow.operators.bash import BashOperator
from airflow.utils.task_group import TaskGroup
from blueprint import Blueprint, BaseModel, Field
from pydantic import ConfigDict

class ExtractConfig(BaseModel):
    model_config = ConfigDict(extra="forbid")  # 防止 YAML 錯字
    source_table: str = Field(description="來源資料表名稱")
    batch_size: int = Field(default=1000, ge=1)

class Extract(Blueprint[ExtractConfig]):
    """從來源資料表擷取資料並分批處理。"""

    def render(self, config: ExtractConfig) -> TaskGroup:
        with TaskGroup(group_id=self.step_id) as group:
            BashOperator(
                task_id="run_extract",
                bash_command=f"run-etl --table {config.source_table} --batch {config.batch_size}"
            )
        return group
```

### 撰寫 DAG YAML

```yaml
# dags/my_pipeline.dag.yaml
dag_id: customer_etl
schedule: "@daily"
description: "每日客戶資料 ETL"

steps:
  extract_customers:
    blueprint: extract
    source_table: raw.customers
    batch_size: 500

  extract_orders:
    blueprint: extract
    depends_on: [extract_customers]
    source_table: raw.orders
    batch_size: 1000
```

### 使用 Jinja2 動態設定

```yaml
dag_id: "{{ env.get('ENV', 'dev') }}_pipeline"
schedule: "{{ var.value.schedule | default('@daily') }}"

steps:
  extract:
    blueprint: extract
    source_table: "raw.{{ context.ds_nodash }}_data"
```

### CLI 驗證工具

```bash
# 列出所有可用的 Blueprint
uvx --from airflow-blueprint blueprint list

# 查看 Blueprint 的設定結構
uvx --from airflow-blueprint blueprint describe extract

# 驗證所有 YAML 設定檔
uvx --from airflow-blueprint blueprint lint

# 互動式建立新的 DAG YAML
uvx --from airflow-blueprint blueprint new
```

### 版本管理

```python
# 原始版本（無後綴）
class Extract(Blueprint[ExtractConfig]):
    def render(self, config): ...

# 新版本（破壞性變更）
class ExtractV2(Blueprint[ExtractV2Config]):
    def render(self, config): ...
```

```yaml
steps:
  legacy:
    blueprint: extract
    version: 1          # 釘選到 v1
    source_table: raw.data
  new:
    blueprint: extract  # 使用最新版本（v2）
    sources: [{table: orders}]
```

## 相關技術

- `airflow-blueprint`（PyPI 套件）
- Pydantic（資料驗證）
- Airflow TaskGroup（任務群組）
- Jinja2（YAML 模板引擎）
- `uvx`（無需安裝的工具執行）
- Astronomer Astro IDE（視覺化 Blueprint 建構器）
- 相關技能：`authoring-dags`（直接撰寫 DAG）、`testing-dags`（測試 DAG）
