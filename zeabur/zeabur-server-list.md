# Zeabur 伺服器清單

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-server-list`

## 描述功能

列出用戶已租用的所有專用伺服器，查看伺服器狀態、IP 位址、供應商資訊，並支援重開機及非互動式 SSH 連線執行遠端指令。此技能用於管理已擁有的伺服器，而非瀏覽可購買的伺服器選項。

## 設計理念

在建立 Zeabur 專案時，必須指定部署的伺服器。因此查看伺服器清單是建立專案前的必要步驟。非互動式環境（如 Claude Code）無法使用互動式 SSH，需改用 `echo '...' |` 管道方式傳入指令，並注意過濾 MOTD 橫幅訊息。

## 使用情境

- 查看目前擁有哪些伺服器及其狀態
- 需要伺服器 IP 位址進行 DNS A 記錄設定
- SSH 登入伺服器執行管理指令
- 重開機卡住的伺服器
- 建立新專案前確認可用的伺服器

## 使用範例

**列出所有伺服器**

```bash
npx zeabur@latest server list -i=false
```

輸出範例：

```
     ID              NAME        IP              PROVIDER   LOCATION         STATUS   VM STATUS
-----------------+-------------+---------------+----------+----------------+--------+----------
 6989b00fd42b...   my-server    103.45.67.89    Hetzner    Singapore, SG    Online   RUNNING
```

**查看特定伺服器詳細資訊**

```bash
npx zeabur@latest server get <server-id> -i=false
```

**重開機伺服器**

```bash
npx zeabur@latest server reboot <server-id> -y
```

**互動式 SSH 連線**

```bash
npx zeabur@latest server ssh <server-id>
```

**非互動式 SSH（在 Claude Code 等自動化環境中使用）**

```bash
# 執行單一指令
echo 'kubectl get pods -A' | npx zeabur@latest server ssh <server-id> -i=false

# 執行多個指令
echo 'kubectl get pods -A; kubectl get svc -A' | npx zeabur@latest server ssh <server-id> -i=false
```

注意：輸出中含有 MOTD 橫幅，解析結果時需過濾無關行。若遠端指令非零退出（如 `grep` 無結果），CLI 會顯示 `ERROR exit status 1`，不代表 SSH 連線失敗。
