# Zeabur 刪除服務

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-service-delete`

## 描述功能

安全地刪除 Zeabur 專案中的指定服務，包含其部署記錄、網域及相關資料。此操作不可逆，必須在執行前向用戶確認服務名稱與 ID。

## 設計理念

刪除服務屬於破壞性操作，必須謹慎確認。流程設計為：先列出服務讓用戶識別目標，顯示服務名稱與 ID 後詢問明確同意，再執行刪除。與刪除整個專案不同，刪除服務只移除特定服務，其餘服務保持不變。

## 使用情境

- 用戶說「刪除服務」、「移除服務」或「拆除服務」
- 清理不再需要的單一服務（保留其他服務）
- 在多服務專案中移除特定元件

## 使用範例

**完整刪除流程**

```bash
# 步驟 1：列出服務以確認目標
npx zeabur@latest service list --project-id <project-id> -i=false --json

# 步驟 2：向用戶確認「確定要刪除 <service-name>（<service-id>）嗎？」

# 步驟 3：確認後執行刪除
npx zeabur@latest service delete -i=false --id <service-id> -y
```

**依 ID 刪除**

```bash
npx zeabur@latest service delete -i=false --id <service-id> -y
```

**旗標說明**

| 旗標 | 說明 |
|------|------|
| `--id` | 指定要刪除的服務 ID |
| `-y, --yes` | 跳過 CLI 確認提示 |
| `-i=false` | 非互動模式（必須使用） |

> 警告：刪除後服務的所有部署、網域及資料將永久消失，無法復原。若需刪除整個專案（包含所有服務），請使用 `zeabur-project-delete`。
