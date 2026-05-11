# Zeabur Template 備份

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-template-backup`

## 描述功能

將線上 Zeabur Template 下載並備份至本地 Git 儲存庫，採用標準化命名規範儲存。當用戶提供 Zeabur Template URL 時，自動擷取 Template Code、下載 YAML 內容，並以正確的目錄結構與檔名儲存，最後建立 Git commit。

## 設計理念

Zeabur Template YAML 可透過在 Template URL 後附加 `.yaml` 直接下載，例如 `https://zeabur.com/templates/1D4DOW.yaml`。備份時採用統一的命名規範：`{service-name}/zeabur-template-{service-name}-{TEMPLATE_CODE}.yaml`，確保檔案容易識別與版本追蹤。

## 使用情境

- 用戶提供 Zeabur Template URL（如 `https://zeabur.com/templates/85IQXQ`）
- 用戶說「儲存這個 Template」、「備份 Template」或「下載 Template YAML」
- 需要在本地保留線上 Template 的副本以供修改
- 建立 Template 版本控制管理

## 使用範例

**完整備份流程**

以 `https://zeabur.com/templates/85IQXQ` 為例：

```bash
# 步驟 1：下載 Template YAML
curl -sL https://zeabur.com/templates/85IQXQ.yaml -o /tmp/template.yaml

# 步驟 2：從 YAML 取得 Template 名稱
grep -A1 'metadata:' /tmp/template.yaml | grep 'name:' | head -1
# 例如：name: "Elasticsearch Single Node with Kibana"

# 步驟 3：轉換為 kebab-case 服務名稱
# "Elasticsearch Single Node with Kibana" → elasticsearch-kibana

# 步驟 4：建立目錄並儲存
REPO=~/Documents/zeabur/zeabur-template
mkdir -p $REPO/elasticsearch-kibana
mv /tmp/template.yaml $REPO/elasticsearch-kibana/zeabur-template-elasticsearch-kibana-85IQXQ.yaml

# 步驟 5：Git commit
cd $REPO
git add elasticsearch-kibana/
git commit -m "feat(elasticsearch-kibana): add Elasticsearch Single Node with Kibana template"

# 步驟 6：若用戶要求則推送
git push
```

**命名規範範例**

| Template 名稱 | 服務名稱 | 檔案名稱 |
|---------------|----------|----------|
| Elasticsearch Single Node with Kibana | elasticsearch-kibana | `zeabur-template-elasticsearch-kibana-85IQXQ.yaml` |
| Dify | dify | `zeabur-template-dify-1D4DOW.yaml` |
| Postiz | postiz | `zeabur-template-postiz-v2.12-X2L3BE.yaml` |

**常見問題排解**

| 問題 | 解決方式 |
|------|----------|
| curl 回傳 HTML 而非 YAML | 確認 Template Code 是否正確 |
| Template 名稱含特殊字元 | 使用簡單 kebab-case 命名目錄 |
| 檔案已存在 | 與現有檔案比較，有更新則覆蓋 |
