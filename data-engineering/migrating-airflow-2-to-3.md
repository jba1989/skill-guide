# 從 Airflow 2 遷移至 Airflow 3

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:migrating-airflow-2-to-3`

## 描述功能

提供將 Apache Airflow 2.x 專案遷移至 Airflow 3.x 的完整指引，包含使用 Ruff 工具自動修復可偵測的問題、手動排查 Ruff 無法處理的變更，以及重要的架構變更說明。

**強烈建議的升級路徑：** 先升級到 Airflow 2.11，再升級到 Airflow 3.0.11 以上（最好直接到 3.1），以確保可以回滾。

## 設計理念

- **工具輔助優先**：使用 Ruff 的 Airflow 專屬規則（AIR30/AIR31 系列）自動修復大多數可偵測問題
- **分批遷移**：按順序執行：自動修復 → 手動掃描 → 逐檔案修正 → 驗證
- **架構變更意識**：Airflow 3 的重大架構變更（Workers 不再直接存取 DB、獨立的 DAG Processor）需要特別關注
- **PostToolUse Hook**：每次編輯後自動提醒執行 Ruff 檢查

## 使用情境

- 將現有的 Airflow 2.x DAG 專案升級到 Airflow 3.x
- 修復升級後出現的匯入錯誤或執行時期錯誤
- 現代化 DAG 程式碼，採用 Airflow 3 的新 API 風格
- 排查 Airflow 3 下的兼容性問題

## 使用範例

### Step 1：使用 Ruff 自動修復

```bash
# 自動修復所有可偵測的 Airflow 遷移問題（安全 + 不安全修復）
ruff check --preview --select AIR --fix --unsafe-fixes .

# 只檢查但不修復（先確認影響範圍）
ruff check --preview --select AIR .
```

Ruff Airflow 規則說明：
- **AIR30 / AIR301 / AIR302**：已移除的程式碼和匯入，**必須修復**
- **AIR31 / AIR311 / AIR312**：棄用的程式碼，仍可運作但**應該修復**

### Step 2：關鍵匯入變更

| Airflow 2.x | Airflow 3.x |
|-------------|-------------|
| `airflow.operators.dummy_operator.DummyOperator` | `airflow.providers.standard.operators.empty.EmptyOperator` |
| `airflow.operators.bash.BashOperator` | `airflow.providers.standard.operators.bash.BashOperator` |
| `airflow.operators.python.PythonOperator` | `airflow.providers.standard.operators.python.PythonOperator` |
| `airflow.decorators.dag` | `airflow.sdk.dag` |
| `airflow.decorators.task` | `airflow.sdk.task` |
| `airflow.datasets.Dataset` | `airflow.sdk.Asset` |

### Step 3：Context 鍵值變更

| 移除的鍵 | 替代方案 |
|---------|---------|
| `execution_date` | `context["dag_run"].logical_date` |
| `tomorrow_ds` | `macros.ds_add(ds, 1)` |
| `yesterday_ds` | `macros.ds_add(ds, -1)` |
| `prev_ds` / `next_ds` | `prev_start_date_success` 或 timetable API |
| `triggering_dataset_events` | `triggering_asset_events` |

### Step 4：替換直接資料庫存取

Airflow 3 中，任務程式碼不能直接存取元資料庫。需替換所有這類模式：

```python
# 錯誤：Airflow 3 中會拋出 RuntimeError
from airflow.utils.session import provide_session
from airflow.models import DagModel

@provide_session
def get_dag_info(session=None):
    return session.query(DagModel).all()  # 這在 Airflow 3 任務中不能使用
```

改用 Airflow Python Client：

```python
# 正確：使用 REST API Client
import os
import airflow_client.client
from airflow_client.client.api.dag_api import DAGApi

_HOST = os.getenv("AIRFLOW__API__BASE_URL")
_TOKEN = os.getenv("DEPLOYMENT_API_TOKEN")

class ListDagsOperator(BaseOperator):
    def execute(self, context):
        config = airflow_client.client.Configuration(host=_HOST, access_token=_TOKEN)
        with airflow_client.client.ApiClient(config) as api_client:
            dags = DAGApi(api_client).get_dags(limit=10)
            self.log.info("找到 %d 個 DAG", len(dags.dags))
```

### Step 5：預設行為變更

| 設定 | Airflow 2 預設 | Airflow 3 預設 |
|------|---------------|---------------|
| `schedule` | `timedelta(days=1)` | `None` |
| `catchup` | `True` | `False` |

### 其他重要變更

- **共用工具匯入**：在 Astro 上，`import common` 改為 `import dags.common`（需要完整路徑）
- **OAuth 回呼 URL**：新增 `/auth/` 前綴（如 `/auth/oauth-authorized/google`）
- **`.airflowignore` 語法**：從正規表達式改為 glob（若需保留舊行為，設定 `AIRFLOW__CORE__DAG_IGNORE_FILE_SYNTAX=regexp`）
- **Cron 排程語意**：`logical_date` 行為改變，若需 Airflow 2 的行為，設定 `AIRFLOW__SCHEDULER__CREATE_CRON_DATA_INTERVAL=True`
- **Callback 行為**：`on_success_callback` 不再於跳過時執行，改用 `on_skipped_callback`

## 相關技術

- Ruff（`ruff check --preview --select AIR`，Airflow 遷移規則）
- `apache-airflow-client`（替換直接 DB 存取的 REST API 客戶端）
- Airflow SDK（`from airflow.sdk import dag, task, Asset`）
- `airflow.providers.standard`（標準操作員的新提供者）
- Astronomer 升級指南：https://www.astronomer.io/docs/astro/airflow3/upgrade-af3
- 相關技能：`testing-dags`（遷移後測試）、`debugging-dags`（排查遷移問題）、`deploying-airflow`（部署遷移後的程式碼）
