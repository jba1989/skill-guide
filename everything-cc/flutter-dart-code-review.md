# Flutter/Dart Code Review

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:flutter-dart-code-review`

## 描述功能

提供一份全面且不依賴特定函式庫的 Flutter/Dart 程式碼審查清單，涵蓋 Widget 最佳實踐、狀態管理模式（BLoC、Riverpod、Provider、GetX、MobX、Signals）、Dart 語言慣用寫法、效能優化、無障礙設計、安全性及Clean Architecture。

## 設計理念

- **函式庫無關（Library-agnostic）**：審查原則適用於所有主流狀態管理方案，不綁定特定框架。
- **清單驅動**：以可勾選的清單形式呈現，方便在 Code Review 過程中逐項確認。
- **涵蓋完整生命週期**：從專案健康度、Dart 語言坑點、Widget 分解、效能、測試、無障礙、平台差異、安全性，到靜態分析，一次到位。
- **防止常見錯誤**：針對 `!` 運算子濫用、未處理的 `Future`、`BuildContext` 非同步洩漏等高頻問題特別標示。

## 使用情境

- 在 PR / Code Review 時，需要一份系統性的 Flutter 審查清單
- 想確認狀態管理架構是否符合最佳實踐（如不可變狀態、正確的 Dispose）
- 評估應用程式的效能優化程度（rebuild 邊界、`const` 使用、圖片快取）
- 確認無障礙設計、國際化（l10n）及安全性是否到位
- 驗證靜態分析設定（`analysis_options.yaml`）是否夠嚴格

## 使用範例

**情境：審查一個使用 Riverpod 的 Flutter 專案**

呼叫 `/everything-claude-code:flutter-dart-code-review`，對當前程式碼進行審查，重點確認：

1. **Dart 語言問題**
   - 避免過度使用 `!`（bang operator），改用 Dart 3 pattern matching
   - 確認沒有 fire-and-forget 的未處理 `Future`
   - 確認無 `print()` 在 production 程式碼中

2. **Widget 最佳實踐**
   ```dart
   // 錯誤：用 boolean flags 表示狀態
   class UserState {
     bool isLoading = false;
     bool hasError = false; // isLoading && hasError 同時為 true 是不合理的！
   }

   // 正確：用 sealed class 表示不可能同時存在的狀態
   sealed class UserState {}
   class UserInitial extends UserState {}
   class UserLoading extends UserState {}
   class UserLoaded extends UserState {
     final User user;
     const UserLoaded(this.user);
   }
   class UserError extends UserState {
     final String message;
     const UserError(this.message);
   }
   ```

3. **BuildContext 安全性**
   - `await` 之後不可使用 `BuildContext`，除非先確認 `context.mounted`

4. **測試覆蓋率**
   - 業務邏輯需 80%+ 行覆蓋率
   - 所有狀態轉換（loading → success、loading → error）均需有對應測試

5. **套件依賴審查**
   - 在 pub.dev 確認評分、最後更新日期及授權
