# /cpp-build 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/cpp-build`

## 描述功能

呼叫 `cpp-build-resolver` agent，以最小化、外科手術式的方式逐一修復 C++ 建置錯誤（包含 CMake 問題、連結器錯誤、範本實例化失敗等），每次修復後重新執行建置確認，最終輸出修復摘要。

## 設計理念

C++ 的建置錯誤往往複雜且相互關聯，需要按照正確的順序處理（先修編譯錯誤，再修連結錯誤，最後處理警告）。agent 會執行靜態分析工具（`clang-tidy`、`cppcheck`）輔助診斷，並嚴格遵守「最小化修改」原則，不做超出修復範圍的重構。

## 使用情境

- `cmake --build build` 執行失敗
- 出現連結器錯誤（undefined references、multiple definitions）
- 範本實例化失敗
- include 路徑或依賴問題
- 拉取他人程式碼後建置中斷

## 使用範例

```
/cpp-build
```

**執行的診斷指令：**
```bash
cmake -B build -S .
cmake --build build 2>&1 | head -100
clang-tidy src/*.cpp -- -std=c++17
cppcheck --enable=all src/
```

**常見錯誤與修復方式：**

| 錯誤 | 典型修復方式 |
|------|-------------|
| `undeclared identifier` | 新增 `#include` 或修正拼字 |
| `no matching function` | 修正參數型別或新增多載 |
| `undefined reference` | 連結函式庫或新增實作 |
| `multiple definition` | 使用 `inline` 或移至 `.cpp` |
| `incomplete type` | 將前向宣告改為 `#include` |
| `cannot convert X to Y` | 新增適當的型別轉換 |
| `CMake Error` | 修正 `CMakeLists.txt` 設定 |

**修復策略優先順序：**
1. 編譯錯誤優先（程式碼必須能編譯）
2. 連結錯誤其次
3. 警告最後（`-Wall -Wextra`）
4. 一次修一個，驗證後再繼續
5. 最小化修改，不做重構

**相關指令：** `/cpp-test`、`/cpp-review`
