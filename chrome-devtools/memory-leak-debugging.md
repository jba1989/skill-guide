# memory-leak-debugging（記憶體洩漏除錯）

> **Plugin：** Chrome DevTools MCP
> **呼叫方式：** `/chrome-devtools-mcp:memory-leak-debugging` 或 `/memory-leak-debugging`

## 描述功能

診斷並解決 JavaScript（前端瀏覽器）與 Node.js（後端伺服器）應用程式中的記憶體洩漏問題。透過擷取堆積快照（Heap Snapshot）並使用 `memlab` 工具分析，精準識別洩漏的根本原因並提供修復建議。

適用於以下問題回報：高記憶體使用量、記憶體不足錯誤（OOM）、程式長時間執行後效能持續下降等。

## 設計理念

**優先使用 memlab，拒絕直接讀取原始快照**：`.heapsnapshot` 檔案極為龐大，直接讀取會消耗大量 Token 且效率低落。正確做法是先用 `take_memory_snapshot` 擷取快照，再透過 `memlab` 自動化分析找出洩漏追蹤路徑。

**隔離洩漏來源**：在開始分析前，必須先判斷洩漏發生在瀏覽器端（client-side）還是 Node.js 端（server-side），以選擇正確的工具與流程。

**常見洩漏來源**：
- 分離的 DOM 節點（Detached DOM nodes）—— 注意：有時是刻意的快取，確認前先詢問使用者
- 未清除的閉包（Uncleaned closures）
- 全域變數（Global variables）
- 未移除的事件監聽器（Event listeners not removed）
- 無限成長的快取（Unbounded caches）

**放大洩漏效果**：重複相同的使用者操作 **10 次**，讓微小的洩漏被放大到容易偵測的程度。

## 使用情境

- 使用者報告瀏覽器分頁或 Node.js 服務記憶體持續增長
- 應用程式長時間運行後出現 OOM（記憶體不足）崩潰
- 需要分析 `.heapsnapshot` 檔案找出洩漏物件
- 想要在發布前確認是否存在記憶體洩漏問題
- 已知某個使用者操作流程會造成記憶體增長，需要找出根本原因

## 使用範例

### 前端瀏覽器記憶體洩漏偵測

**步驟 1：模擬使用者操作並放大洩漏**

```
1. 擷取基準快照（操作前）：
   take_memory_snapshot "./baseline.heapsnapshot"

2. 執行可疑操作流程（重複 10 次放大洩漏）：
   click → fill → navigate → 等待 → 回到原始狀態

3. 擷取目標快照（操作後）：
   take_memory_snapshot "./target.heapsnapshot"

4. 回到原始狀態後，再擷取最終快照：
   take_memory_snapshot "./final.heapsnapshot"
```

**步驟 2：使用 memlab 分析**

```bash
# 安裝 memlab（若尚未安裝）
npm install -g memlab

# 分析三個快照，自動識別洩漏追蹤路徑
memlab analyze \
  --base ./baseline.heapsnapshot \
  --target ./target.heapsnapshot \
  --final ./final.heapsnapshot
```

**步驟 3：根據洩漏追蹤路徑找程式碼**

memlab 輸出的追蹤路徑顯示哪個物件持有對洩漏物件的引用，對應到程式碼中找出並修復洩漏。

### 備援方案：手動比較快照（memlab 不可用時）

```bash
# 使用 skill 內建的比較腳本
node skills/memory-leak-debugging/references/compare_snapshots.js \
  ./baseline.heapsnapshot \
  ./target.heapsnapshot

# 腳本輸出：
# - 按大小排序的前幾大成長物件
# - 三種常見洩漏類型（分離 DOM 節點、閉包、Contexts）的出現情況
```

### 常見洩漏模式與修復

**事件監聽器未移除（最常見）**

```javascript
// 錯誤：元件銷毀時未移除監聽器
class MyComponent {
  constructor() {
    window.addEventListener('resize', this.handleResize.bind(this));
  }
  // 缺少 destroy() 方法
}

// 正確：元件銷毀時清理監聽器
class MyComponent {
  constructor() {
    this.handleResize = this.handleResize.bind(this);
    window.addEventListener('resize', this.handleResize);
  }

  destroy() {
    window.removeEventListener('resize', this.handleResize);
  }
}
```

**無限成長的快取**

```javascript
// 錯誤：快取無上限成長
const cache = new Map();
function getUser(id) {
  if (!cache.has(id)) {
    cache.set(id, fetchUser(id));
  }
  return cache.get(id);
}

// 正確：使用 WeakMap 或設定快取大小上限
const cache = new WeakMap();
// 或使用 LRU 快取限制大小
```

**閉包持有不必要的大物件引用**

```javascript
// 錯誤：閉包持有整個 largeData 物件
function createHandler(largeData) {
  const id = largeData.id; // 只需要 id
  return function handler() {
    console.log(largeData); // 持有整個 largeData
  };
}

// 正確：只擷取需要的欄位
function createHandler(largeData) {
  const id = largeData.id;
  return function handler() {
    console.log(id); // 只持有 id，largeData 可被 GC 回收
  };
}
```
