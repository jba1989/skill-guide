# Sandbox SDK

> **Plugin：** Cloudflare
> **呼叫方式：** `/cloudflare:sandbox-sdk`

## 描述功能

此 skill 協助你使用 Cloudflare Sandbox SDK 建構安全隔離的程式碼執行環境。主要功能包含：

- **隔離執行**：在安全容器中執行不受信任的程式碼，不影響 Worker 本身
- **指令執行**：透過 `sandbox.exec()` 執行 Shell 指令，取得 stdout、stderr、exitCode
- **程式碼直譯器**：使用 `sandbox.runCode()` 以 Python、JavaScript、TypeScript 執行 LLM 生成的程式碼，支援豐富輸出（表格、圖表）
- **檔案系統操作**：讀寫檔案、建立目錄、列出檔案內容
- **連接埠暴露**：透過 `sandbox.exposePort()` 將容器中的 HTTP 服務暴露為預覽 URL
- **OpenAI Agents SDK 整合**：提供 `Shell`、`Editor` 等輔助工具
- **Sandbox 生命週期管理**：懶惰啟動、閒置睡眠、即時銷毀

## 設計理念

- **安全隔離**：每個 Sandbox 在獨立容器中執行，無法存取其他使用者的資料
- **按需啟動**：`getSandbox()` 立即回傳，容器在第一次操作時才懶惰啟動，減少延遲感知
- **使用者隔離**：以使用者 ID 或 Session ID 作為 sandboxId，確保每個使用者有獨立的環境
- **資源管理**：閒置 10 分鐘後自動睡眠，使用完畢應呼叫 `destroy()` 立即釋放資源
- **映像精簡**：基礎映像已包含 Python 3.11 和 Node.js 20，只在必要時擴充相依套件

## 使用情境

- AI 程式碼執行環境（執行 LLM 生成的程式碼）
- 程式碼直譯器（Code Interpreter）功能
- CI/CD 系統中執行測試與建構
- 互動式開發環境（在瀏覽器中運行程式碼）
- 資料分析（執行 pandas、matplotlib 等）
- 多租戶 SaaS 中隔離客戶程式碼

## 使用範例

### 安裝

```bash
npm install @cloudflare/sandbox
docker info  # 本地開發需要 Docker
```

### Wrangler 設定

```jsonc
{
  "containers": [{
    "class_name": "Sandbox",
    "image": "./Dockerfile",
    "instance_type": "lite",
    "max_instances": 1
  }],
  "durable_objects": {
    "bindings": [{ "class_name": "Sandbox", "name": "Sandbox" }]
  },
  "migrations": [{ "new_sqlite_classes": ["Sandbox"], "tag": "v1" }]
}
```

### Worker 入口（必須重新匯出 Sandbox）

```typescript
import { getSandbox } from '@cloudflare/sandbox';
export { Sandbox } from '@cloudflare/sandbox';  // 必要，少了這行 Worker 無法部署

export default {
  async fetch(request: Request, env: Env): Promise<Response> {
    const sandbox = getSandbox(env.Sandbox, 'user-123');
    // 使用 sandbox...
    return new Response("OK");
  }
};
```

### 執行 Shell 指令

```typescript
const sandbox = getSandbox(env.Sandbox, 'user-123');
const result = await sandbox.exec('python --version');
// result: { stdout: "Python 3.11.x", stderr: "", exitCode: 0, success: true }
```

### 程式碼直譯器（AI 推薦用法）

```typescript
// 建立持久狀態的程式碼 context
const ctx = await sandbox.createCodeContext({ language: 'python' });

// 在同一 context 中執行多段程式碼，狀態持續保留
await sandbox.runCode('import pandas as pd; data = [1,2,3]', { context: ctx });
const result = await sandbox.runCode('sum(data)', { context: ctx });
// result.results[0].text = "6"
```

支援語言：`python`、`javascript`、`typescript`

### 檔案系統操作

```typescript
await sandbox.mkdir('/workspace/project', { recursive: true });
await sandbox.writeFile('/workspace/project/main.py', 'print("Hello!")');
const content = await sandbox.readFile('/workspace/project/main.py');
const files = await sandbox.listFiles('/workspace/project');
```

### 暴露 HTTP 服務

```typescript
const { url } = await sandbox.exposePort(8080);
// 回傳預覽 URL（生產環境需要設定萬用字元子網域 *.yourdomain.com）
```

### 何時用什麼方法

| 需求 | 使用方法 | 原因 |
|------|---------|------|
| Shell 指令、腳本 | `sandbox.exec()` | 直接控制、可串流 |
| LLM 生成的程式碼 | `sandbox.runCode()` | 豐富輸出、狀態持久 |
| 建構/測試管線 | `sandbox.exec()` | 取得 exit code、stderr |
| 資料分析 | `sandbox.runCode()` | 支援圖表、表格、pandas |

### 擴充 Dockerfile

```dockerfile
FROM docker.io/cloudflare/sandbox:0.7.0

# 加入 Python 套件
RUN pip install requests beautifulsoup4

# 加入 Node.js 全域套件
RUN npm install -g typescript

# 加入系統套件
RUN apt-get update && apt-get install -y ffmpeg && rm -rf /var/lib/apt/lists/*

EXPOSE 8080
```

### Sandbox 生命週期

- `getSandbox()` 立即回傳，容器在第一次操作時才啟動
- 閒置 10 分鐘後自動睡眠（可透過 `sleepAfter` 設定）
- 使用 `sandbox.destroy()` 立即釋放資源
- 相同的 `sandboxId` 永遠回傳相同的 Sandbox 實例

### 反模式

- 不要使用內部客戶端（`CommandClient`、`FileClient`）— 使用 `sandbox.*` 方法
- 不要省略 Sandbox 匯出 — 少了 `export { Sandbox }` Worker 無法部署
- 多使用者環境不要硬編碼 Sandbox ID — 使用使用者或 Session 識別碼
- 臨時 Sandbox 使用完畢記得呼叫 `destroy()`

## 相關技術

- **Cloudflare Workers**：Sandbox 的呼叫環境
- **Cloudflare Containers**：Sandbox 底層使用的容器基礎設施
- **Durable Objects**：管理 Sandbox 生命週期的有狀態層
- **Docker**：本地開發時模擬容器環境
- **Python 3.11 / Node.js 20**：基礎映像預裝的執行環境
- **OpenAI Agents SDK**：可透過 `@cloudflare/sandbox/openai` 整合
- **Wrangler**：設定與部署 Sandbox 應用
