# Airflow 人工介入（HITL）操作員

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:airflow-hitl`

## 描述功能

在 Airflow DAG 中實作人工介入工作流程，包含審批/拒絕閘道、表單輸入、以及人工驅動的分支邏輯。透過 HITL（Human-in-the-Loop）運算子，工作流程執行將暫停，等待人類透過 Airflow UI 或 REST API 回應。

支援四種運算子：
- `ApprovalOperator`：審批或拒絕，拒絕會跳過下游任務
- `HITLOperator`：選擇選項並填寫表單，回傳所選結果
- `HITLBranchOperator`：選擇下游任務分支，執行選中的分支
- `HITLEntryOperator`：提交表單資料，回傳填入的資料

## 設計理念

- **可延遲（Deferrable）**：所有 HITL 運算子均為可延遲型態，等待人工回應期間不佔用 Worker 槽位，提升資源效率
- **最低 Airflow 3.1+**：這些運算子僅在 Airflow 3.1 以上版本可用
- **UI 整合**：待辦事項可在 Airflow UI 的「Browse → Required Actions」頁面查看
- **REST API 支援**：可透過 REST API 整合外部系統（如 Slack）進行回應

## 使用情境

- 需要人工審核後才能繼續執行的管道（如財務報告審核）
- 需要人工選擇付款方式、部門、或其他選項的工作流程
- 需要人工輸入資料（如優先順序、備注）才能進行下一步的流程
- 希望將人工判斷整合進自動化管道，但又不想透過外部系統

## 使用範例

### 審批閘道

```python
from airflow.providers.standard.operators.hitl import ApprovalOperator
from airflow.sdk import dag, task, chain, Param
from pendulum import datetime

@dag(start_date=datetime(2025, 1, 1), schedule="@daily")
def approval_example():
    @task
    def prepare():
        return "審核季度報告"

    approval = ApprovalOperator(
        task_id="approve_report",
        subject="報告審核",
        body="{{ ti.xcom_pull(task_ids='prepare') }}",
        defaults="Approve",  # 逾時自動核准
        params={"comments": Param("", type="string")},
    )

    @task
    def after_approval(result):
        print(f"決定：{result['chosen_options']}")

    chain(prepare(), approval)
    after_approval(approval.output)

approval_example()
```

### 分支選擇（HITLBranchOperator）

```python
from airflow.providers.standard.operators.hitl import HITLBranchOperator
from airflow.sdk import dag, task, chain
from pendulum import datetime

DEPTS = ["marketing", "engineering", "sales"]

@dag(start_date=datetime(2025, 1, 1), schedule="@daily")
def branch_example():
    branch = HITLBranchOperator(
        task_id="select_dept",
        subject="選擇部門",
        options=[f"撥款給 {d}" for d in DEPTS],
        options_mapping={f"撥款給 {d}": d for d in DEPTS},
        multiple=True,
    )

    for dept in DEPTS:
        @task(task_id=dept)
        def handle(dept_name: str = dept):
            print(f"處理 {dept_name}")
        chain(branch, handle())

branch_example()
```

### 透過 REST API 回應

```python
import requests, os

HOST = os.getenv("AIRFLOW_HOST")
TOKEN = os.getenv("AIRFLOW_API_TOKEN")

# 取得待辦事項
r = requests.get(f"{HOST}/api/v2/hitlDetails/?state=pending",
                 headers={"Authorization": f"Bearer {TOKEN}"})

# 送出回應
requests.patch(
    f"{HOST}/api/v2/hitlDetails/{dag_id}/{run_id}/{task_id}",
    headers={"Authorization": f"Bearer {TOKEN}"},
    json={"chosen_options": ["ACH"], "params_input": {"amount": 1500}}
)
```

## 相關技術

- Apache Airflow 3.1+（必要條件）
- Deferrable Operators（可延遲運算子）
- Airflow REST API v2
- Jinja 模板（用於 `body` 欄位）
- Airflow Callbacks（`on_success_callback`、`on_failure_callback`）
- Astronomer Astro（提供增強的 Required Actions UI）
