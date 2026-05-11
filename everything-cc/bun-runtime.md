# Bun Runtime

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:bun-runtime`

## 描述功能

Bun 是一個快速的全合一 JavaScript 執行環境與工具組，同時扮演執行環境（runtime）、套件管理器（package manager）、打包工具（bundler）和測試執行器（test runner）的角色。此 skill 說明何時選擇 Bun vs Node.js、如何從 Node.js 遷移，以及在 Vercel 等平台上的設定方式。

## 設計理念

Bun 基於 JavaScriptCore 引擎（非 V8）以 Zig 語言實作，提供：
- 大幅快於 npm/yarn 的套件安裝速度
- 原生 TypeScript 支援（無需編譯步驟）
- 內建的 Jest 相容測試 API（`bun test`）
- 與 Node.js 的高度相容性，多數套件直接適用

選擇 Bun 的情境：新的 JS/TS 專案、安裝/執行速度重要的腳本、Vercel 部署，以及希望使用單一工具鏈時。
選擇 Node 的情境：最大生態系相容性需求、依賴已知有 Bun 相容性問題的工具。

## 使用情境

- 採用 Bun 作為新 JS/TS 專案的執行環境
- 從 Node.js 遷移到 Bun
- 撰寫或除錯 Bun 腳本/測試
- 在 Vercel 或其他平台設定 Bun 執行環境
- 需要了解 `bun.lock` vs `bun.lockb` 的差異時

## 使用範例

**安裝依賴與執行腳本：**

```bash
# 安裝依賴（建立/更新 bun.lock 或 bun.lockb）
bun install

# 執行腳本或檔案（直接執行 TypeScript，無需編譯）
bun run dev
bun run src/index.ts
bun src/index.ts
```

**從 Node.js 遷移：**

```bash
node script.js  →  bun run script.js  或  bun script.js
npm install     →  bun install
npm run dev     →  bun run dev
npx some-tool   →  bun x some-tool
```

**測試（Jest 相容 API）：**

```typescript
import { expect, test } from "bun:test";

test("add", () => {
  expect(1 + 2).toBe(3);
});
```

```bash
bun test
bun test --watch
```

**Bun 原生 API：**

```typescript
// 讀取檔案
const file = Bun.file("package.json");
const json = await file.json();

// 啟動 HTTP 伺服器
Bun.serve({
  port: 3000,
  fetch(req) {
    return new Response("Hello");
  },
});
```

**Vercel 部署設定：**

- 在專案設定中將 runtime 設為 Bun
- Build：`bun run build` 或 `bun build ./src/index.ts --outdir=dist`
- Install：`bun install --frozen-lockfile`（確保可重現的部署）

**最佳實踐：**
- 提交 lockfile（`bun.lock` 或 `bun.lockb`）確保安裝可重現
- TypeScript 檔案可直接用 `bun run` 執行，無需額外設定
- 保持依賴更新，Bun 和生態系演進迅速
