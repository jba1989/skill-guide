# Zeabur 服務重啟

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-restart`

## 描述功能

重啟指定的 Zeabur 服務。適用於服務卡住、凍結、環境變數更新後需要套用，或在排查問題後需要重新啟動服務的情況。

## 設計理念

重啟服務需要使用服務 ID（`--id`）而非服務名稱（`--name`），因為名稱查找不穩定。若不知道服務 ID，需先執行 `service list` 取得。重啟是多種問題的快速修復手段，包含啟動順序問題、環境變數更新、映像檔快取問題等。

## 使用情境

- 用戶說「重啟」、「重開服務」或「服務卡住/凍結」
- 更新環境變數後需要套用設定
- 解決 `Connection refused` 等啟動問題後重試
- 清除 `ImagePullBackOff` 或強制重新拉取映像檔

## 使用範例

**重啟服務（已知服務 ID）**

```bash
npx zeabur@latest service restart --id <service-id> -y -i=false
```

**完整工作流程（從查詢到重啟）**

```bash
# 步驟 1：取得服務 ID
npx zeabur@latest service list --project-id <project-id> -i=false

# 步驟 2：重啟目標服務
npx zeabur@latest service restart --id <service-id> -y -i=false
```

**旗標說明**

| 旗標 | 說明 |
|------|------|
| `--id` | 服務 ID（必須使用，不可用名稱） |
| `-y` | 跳過確認提示 |
| `-i=false` | 非互動模式 |

> 注意：務必使用 `--id`（服務 ID），而非 `--name`（服務名稱），後者查找不穩定。
