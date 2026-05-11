# /kotlin-review 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/kotlin-review`

## 描述功能

呼叫 `kotlin-reviewer` agent，對 Kotlin 程式碼進行全面審查，涵蓋慣用模式（idiomatic Kotlin）、Null 安全性、Coroutine 安全性與安全性漏洞。同時執行 `./gradlew build`、`detekt`、`ktlintCheck` 靜態分析。

## 設計理念

Kotlin 有其特定的最佳實踐：避免強制解包（`!!`）、遵循結構化並發（structured concurrency）、善用 Sealed Class 的窮舉性。`/kotlin-review` 特別關注這些 Kotlin 特有的風險點，確保程式碼不只是能運作，而是符合 Kotlin 生態系的習慣。

## 使用情境

- 撰寫或修改 Kotlin 程式碼後
- 提交 Kotlin 變更之前
- 審查含有 Kotlin 程式碼的 Pull Request
- 熟悉新的 Kotlin 程式碼庫
- 學習慣用的 Kotlin 模式

## 使用範例

```
/kotlin-review
```

**審查分類：**

**CRITICAL（必須修復）：**
- SQL/指令注入漏洞
- 無理由的強制解包 `!!`
- 平台型別的 Null 安全性違規
- 使用 `GlobalScope`（違反結構化並發）
- Hardcoded 憑證
- 不安全的反序列化

**HIGH（應該修復）：**
- 應為 immutable 時使用了 mutable 狀態
- 在 coroutine context 中呼叫阻塞操作
- 長迴圈中缺少取消點（cancellation check）
- Sealed type 的非窮舉 `when`
- 函數超過 50 行
- 巢狀深度超過 4 層

**MEDIUM（建議改善）：**
- 非慣用的 Kotlin 寫法（Java 風格）
- 缺少 trailing commas
- Scope function 的誤用或過度巢狀
- 大集合鏈操作未使用 sequence
- 多餘的明確型別標注

**自動執行的靜態分析：**
```bash
./gradlew build
./gradlew detekt
./gradlew ktlintCheck
./gradlew test
```

**核准標準：**

| 狀態 | 條件 |
|------|------|
| 核准 | 無 CRITICAL 或 HIGH 問題 |
| 警告 | 僅有 MEDIUM 問題（謹慎合併） |
| 封鎖 | 發現 CRITICAL 或 HIGH 問題 |

**相關指令：** `/kotlin-build`、`/kotlin-test`
