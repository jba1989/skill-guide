# X API

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:x-api`

## 描述功能

提供與 X（Twitter）的程式化互動，支援發文、閱讀、搜尋和分析。涵蓋 OAuth 認證模式、速率限制處理和平台原生內容發布。

## 設計理念

- OAuth 2.0 Bearer Token 適用於讀取密集操作（搜尋、公開資料）
- OAuth 1.0a 用於需要使用者上下文的操作（發文、管理帳號、DM）
- 速率限制動態讀取回應標頭，而非依賴靜態表格
- 永不在程式碼或日誌中硬編碼 Token

## 使用情境

- 使用者希望程式化發佈推文或串文
- 從 X 讀取時間軸、提及或使用者資料
- 搜尋 X 上的內容、趨勢或對話
- 建構 X 整合或機器人
- 分析和互動追蹤
- 使用者說「發到 X」、「推文」、「X API」或「Twitter API」

## 使用範例

### 認證設定

```bash
# OAuth 2.0 Bearer Token（唯讀操作）
export X_BEARER_TOKEN="your-bearer-token"

# OAuth 1.0a（發文等需要使用者上下文的操作）
export X_API_KEY="your-api-key"
export X_API_SECRET="your-api-secret"
export X_ACCESS_TOKEN="your-access-token"
export X_ACCESS_SECRET="your-access-secret"
```

### 發佈推文

```python
from requests_oauthlib import OAuth1Session
import os

oauth = OAuth1Session(
    os.environ["X_API_KEY"],
    client_secret=os.environ["X_API_SECRET"],
    resource_owner_key=os.environ["X_ACCESS_TOKEN"],
    resource_owner_secret=os.environ["X_ACCESS_SECRET"],
)

resp = oauth.post(
    "https://api.x.com/2/tweets",
    json={"text": "Hello from Claude Code"}
)
resp.raise_for_status()
tweet_id = resp.json()["data"]["id"]
```

### 發佈串文

```python
def post_thread(oauth, tweets: list[str]) -> list[str]:
    ids = []
    reply_to = None
    for text in tweets:
        payload = {"text": text}
        if reply_to:
            payload["reply"] = {"in_reply_to_tweet_id": reply_to}
        resp = oauth.post("https://api.x.com/2/tweets", json=payload)
        tweet_id = resp.json()["data"]["id"]
        ids.append(tweet_id)
        reply_to = tweet_id
    return ids
```

### 搜尋推文

```python
import requests

headers = {"Authorization": f"Bearer {os.environ['X_BEARER_TOKEN']}"}

resp = requests.get(
    "https://api.x.com/2/tweets/search/recent",
    headers=headers,
    params={
        "query": "from:affaanmustafa -is:retweet",
        "max_results": 10,
        "tweet.fields": "public_metrics,created_at",
    }
)
```

### 速率限制處理

```python
import time

remaining = int(resp.headers.get("x-rate-limit-remaining", 0))
if remaining < 5:
    reset = int(resp.headers.get("x-rate-limit-reset", 0))
    wait = max(0, reset - int(time.time()))
    print(f"速率限制接近，{wait} 秒後重置")
```

### 安全原則

- **永不硬編碼 Token** — 使用環境變數或 `.env` 檔案
- **永不提交 `.env` 檔案** — 加入 `.gitignore`
- **如果 Token 洩漏，立即輪換** — 在 developer.x.com 重新產生
- **唯讀操作使用唯讀 Token** — 不需要寫入權限時使用
- **安全儲存 OAuth 機密** — 不在原始碼或日誌中

### 與 Content Engine 整合

1. 使用 `content-engine` 技能產生 X 平台格式內容
2. 驗證長度（單篇推文 280 字元）
3. 使用上述 X API 模式發布
4. 透過 `public_metrics` 追蹤互動
