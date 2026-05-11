# /instinct-import 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/instinct-import <檔案路徑或 URL> [選項]`

## 描述功能

從本地檔案路徑或 HTTP(S) URL 匯入 instincts（直覺規則）到專案或全域範圍。匯入時會自動偵測重複項目，根據信心度決定是否更新，並在儲存前提示使用者確認。

## 設計理念

instincts 的匯入設計考慮了衝突處理——當本地已有相同的 instinct 時，系統會比較兩者的信心度，讓使用者決定保留哪個版本。`--dry-run` 旗標讓使用者在實際匯入前先預覽結果，確保匯入不會意外覆蓋重要的本地知識。

## 使用情境

- 從隊友分享的 YAML 檔案匯入最佳實踐
- 從 GitHub 或其他 URL 匯入公開的 instincts
- 換新電腦後還原備份的 instincts
- 在新加入的專案中載入專案慣例

## 使用範例

**從本地檔案匯入：**
```
/instinct-import team-instincts.yaml
```

**從 URL 匯入：**
```
/instinct-import https://github.com/org/repo/instincts.yaml
```

**預覽模式（不實際匯入）：**
```
/instinct-import team-instincts.yaml --dry-run
```

**強制覆蓋（略過確認）：**
```
/instinct-import team-instincts.yaml --scope global --force
```

**只匯入高信心度的 instincts：**
```
/instinct-import team-instincts.yaml --min-confidence 0.7
```

**匯入流程示範：**
```
匯入 12 個 instincts from: team-instincts.yaml

新的 instincts (8)：
  + use-zod-validation (confidence: 0.7)
  + test-async-functions (confidence: 0.8)

重複的 instincts (3)：
  ! prefer-functional-style
    本地: 0.8, 匯入: 0.7 → 保留本地
  ! test-first-workflow
    本地: 0.75, 匯入: 0.9 → 更新為匯入版本
```

**可用旗標：**

| 旗標 | 說明 |
|------|------|
| `--dry-run` | 預覽模式，不實際匯入 |
| `--force` | 略過確認提示 |
| `--min-confidence <值>` | 只匯入超過門檻的 instincts |
| `--scope <project\|global>` | 目標範圍（預設：project） |

**相關指令：** `/instinct-export`、`/instinct-status`
