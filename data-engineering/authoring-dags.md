# 撰寫 Airflow DAG

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:authoring-dags`

## 描述功能

提供撰寫 Apache Airflow DAG 的完整工作流程和最佳實踐，從探索現有程式碼基礎、規劃結構、實作 DAG，到驗證和測試。使用 `af` CLI 作為回饋迴圈，即時驗證 DAG 的正確性。

## 設計理念

- **先探索後實作**：在寫程式前，先了解現有的程式碼風格、可用的連線、操作員和 Airflow 版本
- **計劃先於程式碼**：提出 DAG 結構並取得使用者確認後才開始實作
- **驗證即時回饋**：每次修改後立即用 `af dags errors` 檢查匯入錯誤，形成快速迭代迴圈
- **測試前徵得同意**：觸發真實的 DAG 執行前，必須先徵得使用者同意

## 使用情境

- 建立新的資料管道 DAG
- 為現有 ETL 流程撰寫 Airflow 版本
- 需要遵循特定程式碼慣例的團隊環境
- 從其他工作流工具遷移到 Airflow

## 使用範例

### 完整工作流程

**Phase 1：探索（Discover）**
```bash
# 了解可用的外部系統連線
af config connections

# 確認 Airflow 版本和可用的操作員
af config version
af config providers

# 查看現有 DAG 的命名慣例
af dags list
```

**Phase 2：規劃（Plan）**
- 確定任務結構和依賴關係
- 確認需要哪些連線和變數
- 確認是否需要新增 Python 套件
- 提出計劃並等待使用者批准

**Phase 3：實作（Implement）**
```python
from airflow.sdk import dag, task, chain
from pendulum import datetime

@dag(
    dag_id="my_etl_pipeline",
    start_date=datetime(2024, 1, 1),
    schedule="@daily",
    tags=["etl", "production"],
)
def my_pipeline():
    @task
    def extract():
        return {"data": "..."}

    @task
    def transform(raw_data):
        return {"processed": raw_data}

    @task
    def load(processed_data):
        print(f"載入資料：{processed_data}")

    chain(extract(), transform(extract()), load(transform(extract())))

my_pipeline()
```

**Phase 4：驗證（Validate）**
```bash
# 檢查匯入錯誤（最重要的第一步）
af dags errors

# 確認 DAG 存在且設定正確
af dags get my_etl_pipeline

# 查看 DAG 警告（棄用警告等）
af dags warnings

# 全面檢查 DAG 結構
af dags explore my_etl_pipeline

# 使用 Astro CLI 快速驗證（不需啟動完整環境）
astro dev parse
```

**Phase 5：測試（Test）**
```bash
# 詢問使用者同意後觸發測試
af runs trigger-wait my_etl_pipeline --timeout 300
```

### Astro CLI 驗證流程

```bash
# 在不啟動完整 Airflow 環境的情況下解析 DAG
astro dev parse

# 驗證通過後，只部署 DAG 檔案（快速）
astro deploy --dags
```

## 相關技術

- Apache Airflow（TaskFlow API、`@dag`、`@task` 裝飾器）
- `af` CLI（`uvx --from astro-airflow-mcp af`）
- Astronomer Astro CLI（`astro dev parse`、`astro deploy --dags`）
- Airflow Operators（BashOperator、PythonOperator、SQLOperator 等）
- Airflow Connections 和 Variables
- `pendulum`（時區感知日期時間處理）
- 相關技能：`testing-dags`（完整測試流程）、`debugging-dags`（排查失敗）、`deploying-airflow`（部署到生產）
