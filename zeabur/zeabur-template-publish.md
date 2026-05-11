# Zeabur Template 發布

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-template-publish`

## 描述功能

將 Template YAML 檔案發布至 Zeabur Marketplace，或更新已發布的 Template。發布後取得 Template Code，可透過專屬 URL 分享讓任何人一鍵部署。此技能不負責編輯 Template YAML（請使用 `zeabur-template`）或部署 Template（請使用 `zeabur-template-deploy`）。

## 設計理念

Template 的生命週期分為三個階段：建立（取得 Code）、更新（使用 Code 修改）、刪除。Template Code 是唯一識別碼，首次建立後必須記錄保存以供後續更新使用。發布或更新後可透過 `template get --raw` 驗證內容是否正確。

## 使用情境

- 用戶說「發布 Template」、「將 Template 上架到 Zeabur」
- 更新已存在的線上 Template 內容
- 刪除不再需要的 Template
- 確認 Template 是否正確上架

## 使用範例

**首次發布新 Template**

```bash
npx zeabur@latest template create -f zeabur-template-myapp.yaml
# 輸出：Template created: VTZ4FX
# 請記錄此 Code，後續更新需要
```

**更新現有 Template**

```bash
npx zeabur@latest template update -c VTZ4FX -f zeabur-template-myapp.yaml
```

Template Code 即為 Template URL 的最後部分：
`https://zeabur.com/templates/VTZ4FX` → Code 為 `VTZ4FX`

**刪除 Template**

```bash
npx zeabur@latest template delete -c VTZ4FX
```

**驗證發布結果**

```bash
# 取得 Template YAML 確認內容
npx zeabur@latest template get -c VTZ4FX --raw
```

或直接在瀏覽器開啟：`https://zeabur.com/templates/VTZ4FX`

**完整工作流程**

```bash
# 第一次：發布並記錄 Code
npx zeabur@latest template create -f zeabur-template-myapp.yaml
# → Template created: VTZ4FX

# 後續修改：使用 Code 更新
npx zeabur@latest template update -c VTZ4FX -f zeabur-template-myapp.yaml

# 確認結果
npx zeabur@latest template get -c VTZ4FX --raw
```
