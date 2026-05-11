# Click Path Audit

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:click-path-audit`

## 描述功能

透過追蹤每個使用者介面觸控點（按鈕、表單提交、切換等）的完整狀態變更序列，找出靜態程式碼閱讀無法發現的 Bug：函式各自正常運作，但合在一起互相取消、產生錯誤的最終狀態，或讓 UI 處於不一致的狀態。此方法專門解決系統化除錯找不到問題，但使用者卻回報按鈕壞掉的情況。

## 設計理念

傳統除錯檢查：函式是否存在、是否崩潰、是否回傳正確型別。但它**無法**檢查：
- **最終 UI 狀態是否與按鈕標籤所承諾的一致？**
- **函式 B 是否靜默地撤銷了函式 A 剛做的事？**
- **共享狀態（Zustand/Redux/context）的副作用是否取消了預期行為？**

這個方法的核心是先建立狀態儲存的「副作用地圖」，然後追蹤每個處理器中的呼叫序列，識別衝突。

## 使用情境

- 系統化除錯找不到 Bug，但使用者回報 UI 壞掉
- 修改任何 Zustand store action 後（檢查所有呼叫端）
- 任何觸及共享狀態的重構後
- 上線前對關鍵使用者流程進行審查
- 按鈕「什麼都不做」——這是最適合此工具的情況

## 使用範例

**啟發此 skill 的真實案例：**

```typescript
// ThreadList.tsx「新郵件」按鈕
onClick={() => {
  useEmailStore.getState().setComposeMode(true)   // ✓ 設定 composeMode = true
  useEmailStore.getState().selectThread(null)      // ✗ 副作用：重設 composeMode = false
}}
```

系統化除錯找不到這個問題，因為：按鈕有 onClick handler（不是死連結）、兩個函式都存在（沒有缺失配線）、兩個函式都不崩潰（沒有執行期錯誤）、資料型別正確（沒有型別不符）。

**Click-Path Audit 發現它**，因為步驟 1 建立了 `selectThread` 會重設 `composeMode` 的副作用地圖。

**執行步驟：**

**Step 1：建立狀態儲存副作用地圖**

```
STORE: emailStore
  setComposeMode(bool) → 設定: {composeMode}
  selectThread(thread|null) → 設定: {selectedThread, ...} 重設: {composeMode: false}
  
危險重設（設定自己不擁有的欄位）：
  selectThread → 重設 composeMode（由 setComposeMode 擁有）
```

**Step 2：審查每個觸控點**

```
觸控點: [New Email 按鈕] 在 [ThreadList.tsx:42]
  呼叫 1: setComposeMode(true) → 設定 {composeMode: true}
  呼叫 2: selectThread(null) → 重設 {composeMode: false} ← 衝突
  預期: 使用者看到撰寫模式開啟
  實際: composeMode 是 false，因為呼叫 2 重設了它
  結論: BUG — Sequential Undo
```

**六種 Bug 模式：**
1. **Sequential Undo**：後面的呼叫撤銷前面的呼叫
2. **Async Race**：非同步呼叫以錯誤順序解析
3. **Stale Closure**：閉包捕獲了過期的狀態
4. **Missing State Transition**：按鈕標籤承諾了但實際沒做的事
5. **Conditional Dead Path**：某條件始終為 false，導致實際動作永不執行
6. **useEffect Interference**：useEffect 觀察狀態並重設它

**範圍控制：**
- **全應用程式審查**：上線前或大型重構後，啟動多個平行代理（每頁一個）
- **單頁審查**：建立新頁面後或使用者回報按鈕壞掉
- **以 Store 為焦點的審查**：修改 Zustand store 後，審查所有使用受影響 action 的元件
