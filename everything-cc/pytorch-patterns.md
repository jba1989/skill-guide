# PyTorch 開發模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:pytorch-patterns`

## 描述功能

提供 PyTorch 深度學習的慣用模式與最佳實踐，用於建構穩固、高效且可重現的訓練流程、模型架構和資料載入。涵蓋設備無關程式碼、可重現性設定、混合精度訓練、梯度檢查點，以及 PyTorch 2.0+ 的 `torch.compile`。

## 設計理念

- 設備無關（Device-Agnostic）— 程式碼在 CPU 和 GPU 上皆可運行
- 可重現性優先（Reproducibility First）— 設定所有隨機種子
- 明確的張量形狀管理（Explicit Shape Management）— 文件化並驗證形狀
- 訓練/評估模式明確切換（`model.train()` / `model.eval()`）

## 使用情境

- 撰寫新 PyTorch 模型或訓練腳本
- 審查深度學習程式碼
- 除錯訓練迴圈或資料流程
- 優化 GPU 記憶體使用或訓練速度
- 建立可重現的實驗

## 使用範例

### 設備無關程式碼

```python
# 好：設備無關
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
model = MyModel().to(device)
data = data.to(device)

# 壞：硬編碼設備（無 GPU 時崩潰）
# model = MyModel().cuda()  -- 避免
```

### 可重現性設定

```python
def set_seed(seed: int = 42) -> None:
    torch.manual_seed(seed)
    torch.cuda.manual_seed_all(seed)
    np.random.seed(seed)
    random.seed(seed)
    torch.backends.cudnn.deterministic = True
    torch.backends.cudnn.benchmark = False
```

### 標準訓練迴圈

```python
def train_one_epoch(model, dataloader, optimizer, criterion, device, scaler=None):
    model.train()  # 永遠設定訓練模式
    total_loss = 0.0

    for batch_idx, (data, target) in enumerate(dataloader):
        data, target = data.to(device), target.to(device)
        optimizer.zero_grad(set_to_none=True)  # 比 zero_grad() 更高效

        with torch.amp.autocast("cuda", enabled=scaler is not None):
            output = model(data)
            loss = criterion(output, target)

        if scaler is not None:
            scaler.scale(loss).backward()
            torch.nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
            scaler.step(optimizer)
            scaler.update()
        else:
            loss.backward()
            optimizer.step()

        total_loss += loss.item()

    return total_loss / len(dataloader)
```

### 優化的 DataLoader

```python
dataloader = DataLoader(
    dataset,
    batch_size=32,
    shuffle=True,
    num_workers=4,           # 平行資料載入
    pin_memory=True,         # 加速 CPU-to-GPU 傳輸
    persistent_workers=True, # 在 Epoch 間保留 Worker
    drop_last=True,          # BatchNorm 需要一致批次大小
)
```

### 要避免的反模式

- 評估時忘記呼叫 `model.eval()`（Dropout 仍在運行！）
- 在 `backward()` 之前呼叫 `.item()`（會從計算圖分離，導致錯誤）
- 在訓練迴圈內反覆將模型移至 GPU（應在迴圈前執行一次）
- 儲存整個模型物件（使用 `state_dict()` 代替）

### PyTorch 慣用語速查

| 慣用語 | 說明 |
|-------|------|
| `model.train()` / `model.eval()` | 訓練/評估前永遠設定模式 |
| `torch.no_grad()` | 推論時停用梯度 |
| `optimizer.zero_grad(set_to_none=True)` | 更高效的梯度清除 |
| `torch.amp.autocast` | 混合精度（2x 速度提升） |
| `pin_memory=True` | 加速 CPU 到 GPU 資料傳輸 |
| `torch.compile` | JIT 編譯（2.0+）|
| `weights_only=True` | 安全模型載入 |
