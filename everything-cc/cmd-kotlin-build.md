# /kotlin-build 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/kotlin-build`

## 描述功能

呼叫 `kotlin-build-resolver` agent，以最小化、外科手術式的方式逐一修復 Kotlin/Gradle 建置錯誤（包含編譯器警告、detekt 違規、依賴問題等），每次修復後重新執行建置確認，最終輸出修復摘要。

## 設計理念

Kotlin 建置錯誤的種類多樣，從型別不符、非窮舉式 when 表達式，到 Gradle 依賴解析問題都有。本指令按照正確的優先順序處理（先修建置錯誤，再修 detekt，最後修格式化問題），且每次只改最小範圍的程式碼。

## 使用情境

- `./gradlew build` 執行失敗
- Kotlin 編譯器回報錯誤
- `./gradlew detekt` 回報違規
- Gradle 依賴解析失敗
- 拉取他人程式碼後建置中斷

## 使用範例

```
/kotlin-build
```

**執行的診斷指令：**
```bash
./gradlew build
./gradlew detekt
./gradlew ktlintCheck
./gradlew dependencies --configuration runtimeClasspath | head -100
./gradlew build --refresh-dependencies  # 當快取或依賴有問題時
```

**常見錯誤與修復方式：**

| 錯誤 | 典型修復方式 |
|------|-------------|
| `Unresolved reference: X` | 新增 import 或依賴 |
| `Type mismatch` | 修正型別轉換或賦值 |
| `'when' must be exhaustive` | 新增缺少的 sealed class 分支 |
| `Suspend function can only be called from coroutine` | 新增 `suspend` 修飾詞 |
| `Smart cast impossible` | 使用本地 `val` 或 `let` |
| `None of the following candidates is applicable` | 修正引數型別 |
| `Could not resolve dependency` | 修正版本或新增 repository |

**修復策略優先順序：**
1. 建置錯誤優先
2. Detekt 違規其次
3. ktlint 格式化最後
4. 一次修一個，驗證後再繼續
5. 最小化修改，不做重構

**相關指令：** `/kotlin-test`、`/kotlin-review`
