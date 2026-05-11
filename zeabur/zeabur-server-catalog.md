# Zeabur 伺服器型號目錄

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-server-catalog`

## 描述功能

瀏覽 Zeabur 平台上所有可租用的專用伺服器選項，包含各供應商的地區、規格與價格資訊。支援依供應商、國家、CPU 核心數、記憶體及 GPU 需求進行篩選，方便用戶選擇最適合的伺服器方案。

## 設計理念

伺服器目錄與已租用伺服器清單是兩個不同的概念。目錄（catalog）用於瀏覽可購買的選項，而 `server list` 則用於查看已擁有的伺服器。目錄回傳 JSON 格式，價格以美分（cents）計算，需除以 100 換算為美元月費。

## 使用情境

- 想了解有哪些伺服器方案可供選擇時
- 用戶詢問「有哪些伺服器」、「顯示伺服器價格」或「比較伺服器方案」
- 在租用伺服器前需要確認規格與價格
- 需要篩選特定地區或規格的伺服器

## 使用範例

**取得所有可用伺服器選項（JSON 格式）**

```bash
npx zeabur@latest server catalog -i=false
```

回傳格式範例：

```json
{
  "providers": [
    {
      "code": "hetzner",
      "name": "Hetzner",
      "regions": [
        {
          "id": "fsn1",
          "name": "Falkenstein",
          "country": "DE",
          "plans": [
            {
              "name": "CAX11",
              "cpu": 2,
              "memory": 4096,
              "disk": 40,
              "price": 399,
              "available": true
            }
          ]
        }
      ]
    }
  ]
}
```

注意：`price` 為美分，399 代表每月 $3.99 美元。

**篩選特定條件的伺服器**

```bash
# 篩選德國境內 4 核以上的伺服器
npx zeabur@latest server catalog --country DE --min-cpu 4 -i=false

# 只顯示 GPU 方案
npx zeabur@latest server catalog --gpu -i=false

# 指定供應商
npx zeabur@latest server catalog --provider hetzner -i=false
```

**篩選旗標說明**

| 旗標 | 說明 |
|------|------|
| `--provider` | 依供應商代碼篩選（如 `hetzner`） |
| `--country` | 依國家代碼篩選（如 `DE`、`JP`） |
| `--min-cpu` | 最低 CPU 核心數 |
| `--min-memory` | 最低記憶體（MB） |
| `--gpu` | 只顯示 GPU 方案 |

**確認方案後租用伺服器**

從目錄 JSON 中取得 `provider`、`region` 和 `plan` 後執行：

```bash
npx zeabur@latest server rent --provider hetzner --region fsn1 --plan CAX11 -y -i=false
```
