# Airflow 3 外掛系統

> **Plugin：** Astronomer / Data Engineering
> **呼叫方式：** `/astronomer-data:airflow-plugins`

## 描述功能

協助開發 Airflow 3.1+ 外掛（Plugins），讓你能夠在 Airflow 進程中嵌入 FastAPI 應用程式、React UI、中介軟體（Middleware）、Jinja 巨集、操作員連結按鈕，以及自訂時間表，無需額外的伺服器或容器。

支援的外掛元件類型：
- **FastAPI 自訂 API 端點**：在 Airflow 進程中掛載 FastAPI 應用
- **導覽列連結**（external_views）：在 Airflow UI 加入自訂頁面或連結
- **React 元件**：嵌入自訂 React 應用程式
- **API 中介軟體**：攔截所有 Airflow API 請求
- **Jinja 巨集**：在 DAG 模板中使用的可重用 Python 函式
- **操作員額外連結**：在任務詳情頁面新增按鈕
- **自訂時間表**：自訂排程邏輯

## 設計理念

- **Airflow 3 原生**：使用 FastAPI 取代 Airflow 2 的 Flask/AppBuilder，絕對不要使用 `flask`、`flask_appbuilder` 或 `appbuilder_views`
- **相對路徑優先**：所有 HTML/JS 資源路徑和 `fetch()` 呼叫都使用相對路徑，避免在反向代理後面出問題
- **非同步安全**：所有 SDK 或 SQLAlchemy 的同步呼叫都要用 `asyncio.to_thread()` 包裝
- **安全性自負**：FastAPI 外掛端點預設不受 Airflow 認證保護，需自行加入認證

## 使用情境

- 需要在 Airflow UI 中嵌入自訂監控儀表板
- 希望新增自訂 API 端點讓外部系統呼叫（如觸發 DAG、查詢狀態）
- 想在 Airflow 介面中整合第三方工具（如資料品質報告）
- 需要為特定操作員新增外部連結按鈕（如連到 Grafana、DataDog）
- 想透過 Jinja 巨集提供可重用的模板函式給所有 DAG 使用

## 使用範例

### 最小外掛結構

```
plugins/
  my-plugin/
    plugin.py
    static/
      index.html
      app.js
    assets/
      icon.svg
```

### 基本外掛定義

```python
from pathlib import Path
from airflow.plugins_manager import AirflowPlugin
from fastapi import FastAPI
from fastapi.staticfiles import StaticFiles
from fastapi.responses import FileResponse

BASE_DIR = Path(__file__).parent

app = FastAPI(title="我的外掛")
app.mount("/static", StaticFiles(directory=BASE_DIR / "static"), name="static")

class MyPlugin(AirflowPlugin):
    name = "my_plugin"

    fastapi_apps = [
        {
            "app": app,
            "url_prefix": "/my-plugin",
            "name": "My Plugin",
        }
    ]

    external_views = [
        {
            "name": "My Plugin",
            "href": "my-plugin/ui",      # 不可有開頭斜線
            "destination": "nav",
            "category": "browse",
            "url_route": "my-plugin",
        }
    ]

@app.get("/ui", response_class=FileResponse)
async def serve_ui():
    return FileResponse(BASE_DIR / "static" / "index.html")
```

### 呼叫 Airflow REST API（需要 apache-airflow-client）

```python
from fastapi import HTTPException
import asyncio
import airflow_client.client as airflow_sdk
from airflow_client.client.api import DAGApi

@app.get("/api/dags")
async def list_dags():
    try:
        def _fetch():
            with airflow_sdk.ApiClient(_make_config()) as client:
                return DAGApi(client).get_dags(limit=100).dags
        dags = await asyncio.to_thread(_fetch)
        return [{"dag_id": d.dag_id, "is_paused": d.is_paused} for d in dags]
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### 自訂 Jinja 巨集

```python
def format_confidence(confidence: float) -> str:
    return f"{confidence * 100:.2f}%"

class MyPlugin(AirflowPlugin):
    name = "my_plugin"
    macros = [format_confidence]
```

在 DAG 模板中使用：`{{ macros.my_plugin.format_confidence(0.95) }}`

## 相關技術

- Apache Airflow 3.1+
- FastAPI（取代 Flask/AppBuilder）
- `apache-airflow-client`（Airflow REST API Python SDK）
- `asyncio.to_thread()`（非同步包裝同步呼叫）
- Starlette `StaticFiles`、`StreamingResponse`
- JWT Token 管理（Airflow API 認證）
- React（實驗性的 react_apps 功能）
- Astronomer Astro CLI（`astro dev restart`、`astro dev logs`）
