# /devfleet 指令

> **Plugin：** Everything Claude Code (ECC)
> **類型：** Command（指令）
> **呼叫方式：** `/devfleet`

## 描述功能

透過 Claude DevFleet 協調多個平行執行的 Claude Code agents。從自然語言描述中自動規劃專案任務（mission DAG），將各 agent 分派到獨立的 git worktree 執行，監控進度，並讀取結構化的完成報告。

需要先安裝 DevFleet MCP server：
```bash
claude mcp add devfleet --transport http http://localhost:18801/mcp
```

## 設計理念

複雜的軟體專案可以拆分成多個相互依賴的子任務，由不同的 agent 平行執行，大幅縮短完成時間。DevFleet 提供了任務 DAG（有向無環圖）的依賴管理、自動分派、進度監控與結果彙整，讓使用者只需描述專案目標，其餘由系統自動處理。

每個 agent 在獨立的 git worktree 中工作，完成後自動合併回主線。

## 使用情境

- 需要平行執行多個獨立開發任務（如：前後端分離開發）
- 大型功能拆分成多個模組，需要協調執行順序
- 重構、測試補充、文件更新等可平行化的工作
- 監控多個 agent 的工作進度
- 讀取各 agent 的完成報告並彙整結果

## 使用範例

**完整工作流程：**

```
1. 規劃專案（產生任務 DAG）
mcp__devfleet__plan_project(prompt="建立一個用戶認證系統，包含登入、註冊和密碼重設")

2. 確認計畫後分派第一個任務
mcp__devfleet__dispatch_mission(mission_id="M1")

3. 監控進度
mcp__devfleet__get_dashboard()
mcp__devfleet__get_mission_status(mission_id="M1")

4. 讀取完成報告
mcp__devfleet__get_report(mission_id="M1")
```

**可用工具：**

| 工具 | 用途 |
|------|------|
| `plan_project(prompt)` | 從描述自動規劃任務鏈 |
| `create_project(name, path?, description?)` | 手動建立專案 |
| `create_mission(project_id, title, prompt, depends_on?, auto_dispatch?)` | 新增任務 |
| `dispatch_mission(mission_id, model?, max_turns?)` | 啟動 agent |
| `cancel_mission(mission_id)` | 停止執行中的 agent |
| `get_mission_status(mission_id)` | 查看進度 |
| `get_report(mission_id)` | 讀取完成報告 |
| `get_dashboard()` | 系統總覽 |

**注意：** 分派前必須先向使用者確認計畫（除非使用者說「直接執行」）。
