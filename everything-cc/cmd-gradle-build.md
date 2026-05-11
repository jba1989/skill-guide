# /gradle-build 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/gradle-build`

## 描述功能

針對 Android 和 Kotlin Multiplatform（KMP）專案，以漸進式方式修復 Gradle 建置錯誤與 Kotlin 編譯問題。自動偵測專案類型（KMP 或 Android）並執行對應的建置指令，逐一修復錯誤並驗證。

## 設計理念

Gradle 專案的建置錯誤往往比其他語言更複雜，涉及模組依賴、KMP 的 expect/actual 配對、Compose 編譯器版本相容性等問題。本指令將錯誤分類後按優先順序處理：先修設定錯誤，再修依照依賴順序排列的編譯錯誤。

## 使用情境

- `./gradlew build` 執行失敗
- Kotlin 編譯器回報錯誤
- `./gradlew detekt` 回報違規
- Gradle 依賴解析失敗
- KMP 的 expect/actual 不配對
- Compose 編譯器版本不相容
- 拉取他人程式碼後建置中斷

## 使用範例

```
/gradle-build
```

**自動偵測的建置指令：**

| 專案類型 | 建置指令 |
|---------|---------|
| KMP（含 `composeApp/`） | `./gradlew composeApp:compileKotlinMetadata` |
| Android（含 `app/`） | `./gradlew app:compileDebugKotlin` |
| 多模組專案 | `./gradlew assemble` |
| 配置 Detekt | `./gradlew detekt` |

**常見錯誤與修復方式：**

| 錯誤 | 修復方式 |
|------|---------|
| `commonMain` 中找不到參考 | 確認依賴在 `commonMain.dependencies {}` 中 |
| expect 宣告無 actual | 在各平台 source set 中新增 `actual` 實作 |
| Compose 編譯器版本不符 | 在 `libs.versions.toml` 對齊 Kotlin 和 Compose 版本 |
| 重複的 class | 執行 `./gradlew dependencies` 找出衝突依賴 |
| KSP 錯誤 | 執行 `./gradlew kspCommonMainKotlinMetadata` 重新產生 |

**自動停止條件（需詢問使用者）：**
- 一次修復導致更多錯誤
- 同一個錯誤修了 3 次仍未解決
- 需要新增依賴或改變模組結構
- Gradle sync 本身失敗（設定階段錯誤）
- 錯誤出現在產生的程式碼中（Room、SQLDelight、KSP）
