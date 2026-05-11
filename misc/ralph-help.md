# Ralph Loop 說明

> **Plugin：** ralph-loop
> **類型：** Command
> **呼叫方式：** `/ralph-loop:help`

## 描述功能

顯示 Ralph Loop Plugin 的完整說明文件，包括核心概念介紹、所有可用指令的語法與選項，以及使用範例。適合第一次接觸 Ralph 技術的使用者，或需要快速查閱指令語法時使用。

## 設計理念

Ralph Loop 實作了由 Geoffrey Huntley 開創的「Ralph Wiggum 技術」——一種以持續 AI 迭代為核心的開發方法論。其核心概念是將相同的提示詞反覆餵給 Claude，讓 Claude 在每次迭代中看到自己前一次的工作成果，逐步趨近完成目標，而非一次性完成所有工作。

基本運作原理：
```bash
while :; do
  cat PROMPT.md | claude-code --continue
done
```

每次迭代 Claude 接收相同提示，修改檔案，嘗試結束，Stop hook 攔截並再次餵入相同提示，Claude 看到上次的工作成果，繼續改進。

## 使用情境

- 第一次使用 Ralph Loop，需要了解基本概念
- 忘記指令選項語法，需要快速查閱
- 想了解完成承諾（completion promise）機制如何運作
- 想知道 Ralph 技術適合與不適合哪些場景

## 使用範例

```
/ralph-loop:help
```

執行後會顯示：
- Ralph Loop 的核心概念與運作原理
- `/ralph-loop` 指令的完整語法與選項說明
- `/cancel-ralph` 指令說明
- 完成承諾（`<promise>` 標籤）的使用方式
- 適合使用 Ralph 的場景（反覆迭代型任務）
- 不適合使用 Ralph 的場景（需要人類判斷的任務）

## Ralph 適用與不適用場景

**適合：**
- 有明確成功標準的任務（例如「所有測試通過」）
- 需要多次嘗試才能收斂的問題
- 綠地（greenfield）專案開發
- 需要自我修正的迭代式開發

**不適合：**
- 需要人類判斷或設計決策的任務
- 一次性操作
- 成功標準不明確的任務
- 生產環境問題除錯（應使用針對性除錯）
