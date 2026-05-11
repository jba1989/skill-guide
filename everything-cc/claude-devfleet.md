# Claude DevFleet

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:claude-devfleet`

## 描述功能

透過 Claude DevFleet 編排多代理程式碼任務——規劃專案、在隔離的 git worktree 中派送平行代理、監控進度，以及讀取結構化報告。每個代理在獨立的 git worktree 中執行，完成後自動合併。需要透過 MCP 連接到運行中的 Claude DevFleet 實例。

## 設計理念

DevFleet 將任務拆解為有依賴關係的任務鏈（mission DAG），並以以下原則運作：
- 每個任務（mission）在獨立的 git worktree 中執行，互不干擾
- 任務依賴（`depends_on`）確保執行順序，無依賴的任務可平行執行
- 預設最多同時執行 3 個代理，任務完成時自動釋放 slot
- 每個任務完成後產生結構化報告（變更的檔案、完成事項、錯誤、後續步驟）

工作流程：Plan → 展示計畫給使用者確認 → Dispatch → Monitor → Report

## 使用情境

- 需要派送多個 Claude Code 代理平行處理程式碼任務
- 大型功能開發需要拆分為有依賴關係的子任務
- 需要監控多個代理的執行進度
- 任務之間有明確的前後依賴關係（DAG）

前置條件：需要已運行的 Claude DevFleet 實例，並透過 MCP 連接：
```bash
claude mcp add devfleet --transport http http://localhost:18801/mcp
```

## 使用範例

**完整自動流程（plan and launch）：**

```
1. plan_project(prompt="建立一個帶有認證和測試的 REST API")
   → 產生 project_id + 任務鏈（含依賴關係）

2. 向使用者展示計畫，確認後

3. dispatch_mission(mission_id=<root_mission_id>)
   → 其餘任務因 auto_dispatch=true 會在依賴完成時自動啟動

4. 輪詢進度：get_mission_status(mission_id=...) 或 get_dashboard()

5. 報告：get_report(mission_id=...) 取得每個任務的結構化報告
```

**手動分步控制：**

```
1. create_project(name="My Project") → project_id
2. create_mission(project_id, title="實作功能", prompt="...", auto_dispatch=true)
   → impl_mission_id
3. create_mission(project_id, title="撰寫測試", prompt="...",
   auto_dispatch=true, depends_on=[impl_mission_id])
4. dispatch_mission(impl_mission_id) → 實作完成後測試自動啟動
5. get_report(mission_id) 取得結果
```

**主要工具一覽：**

| 工具 | 用途 |
|------|------|
| `plan_project(prompt)` | AI 將描述拆解為有依賴鏈的任務 |
| `dispatch_mission(id)` | 啟動代理執行任務 |
| `get_mission_status(id)` | 查看任務進度（不阻塞） |
| `wait_for_mission(id)` | 等待任務完成（最多 600 秒） |
| `get_report(id)` | 讀取結構化報告 |
| `get_dashboard()` | 系統總覽：運行中代理、統計、最近活動 |
| `cancel_mission(id)` | 停止運行中的代理 |

**注意事項：**
- 永遠在派送前向使用者確認計畫
- 任務失敗時先讀取報告再重試
- 任務依賴形成 DAG——不能有循環依賴
- 合併衝突時，變更保留在代理的 worktree 分支待手動解決
