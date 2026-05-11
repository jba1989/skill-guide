# Zeabur 刪除專案

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-project-delete`

## 描述功能

安全地刪除 Zeabur 專案，包含其下所有服務、部署記錄與資料。此操作不可逆，因此在執行前必須向用戶確認專案名稱與 ID，確保不會誤刪重要專案。

## 設計理念

刪除專案屬於破壞性操作，必須謹慎執行。技能要求在執行刪除前先列出所有專案，確認目標後再詢問用戶明確同意，最後才執行刪除指令。不可批次刪除多個專案，每個專案都需要獨立確認。

## 使用情境

- 用戶說「刪除專案」、「移除專案」或「清理專案」
- 刪除測試用或臨時性專案
- 在 Template 開發迭代中，需要刪除失敗的部署重新開始
- 清理不再使用的部署環境

## 使用範例

**完整刪除流程**

```bash
# 步驟 1：列出所有專案以確認目標
npx zeabur@latest project list -i=false

# 步驟 2：向用戶確認「確定要刪除 <project-name>（<project-id>）嗎？」

# 步驟 3：確認後執行刪除
npx zeabur@latest project delete -i=false --id <project-id> -y
```

**依 ID 刪除**

```bash
npx zeabur@latest project delete -i=false --id <project-id> -y
```

**依名稱刪除**

```bash
npx zeabur@latest project delete -i=false -n "<project-name>" -y
```

**搜尋特定專案名稱**

```bash
npx zeabur@latest project list -i=false 2>/dev/null | grep "<project-name>"
```

**旗標說明**

| 旗標 | 說明 |
|------|------|
| `--id` | 指定要刪除的專案 ID |
| `-n, --name` | 指定要刪除的專案名稱 |
| `-y, --yes` | 跳過 CLI 確認提示 |
| `-i=false` | 非互動模式（必須使用） |

> 警告：刪除後所有服務、部署與資料將永久消失，無法復原。
