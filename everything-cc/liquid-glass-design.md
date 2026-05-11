# Liquid Glass Design（液態玻璃設計系統）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:liquid-glass-design`

## 描述功能

提供 iOS 26 Liquid Glass 設計系統的實作模式，這是一種動態玻璃材質，能模糊後方內容、反射周圍的顏色與光線，並對觸控和指針互動做出反應。涵蓋 SwiftUI、UIKit 和 WidgetKit 的整合方式。

## 設計理念

- **GlassEffectContainer 優先**：多個玻璃元素必須包裝在容器中，才能實現形態融合（Morphing）並優化渲染效能。
- **`spacing` 控制融合**：容器的 `spacing` 參數決定元素多近才會融合為一個玻璃形狀。
- **`@Namespace` 驅動過渡動畫**：使用 `glassEffectID` 搭配 `@Namespace`，在視圖層級變化時實現平滑的形態過渡。
- **`interactive()` 明確選擇加入**：只有需要回應使用者互動的元素才加上此修飾符，不是所有玻璃都需要互動。

## 使用情境

- 為 iOS 26+ App 實作新的設計語言
- 實作玻璃風格按鈕、卡片、工具列或容器
- 建立玻璃元素之間的形態過渡動畫
- 為 Widget 套用 Liquid Glass 效果
- 將現有的模糊/材質效果遷移至新的 Liquid Glass API

## 使用範例

### 基本玻璃效果

```swift
Text("Hello, World!")
    .font(.title)
    .padding()
    .glassEffect()  // 預設：regular 變體，capsule 形狀
```

### 客製化形狀和色調

```swift
Text("重要按鈕")
    .font(.title)
    .padding()
    .glassEffect(.regular.tint(.orange).interactive(), in: .rect(cornerRadius: 16.0))
```

### 玻璃按鈕樣式

```swift
Button("點擊") { }
    .buttonStyle(.glass)

Button("重要操作") { }
    .buttonStyle(.glassProminent)
```

### GlassEffectContainer（多元素必用）

```swift
GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .frame(width: 80.0, height: 80.0)
            .glassEffect()

        Image(systemName: "eraser.fill")
            .frame(width: 80.0, height: 80.0)
            .glassEffect()
    }
}
// spacing: 元素在此距離內會融合玻璃形狀
```

### 形態過渡動畫

```swift
@State private var isExpanded = false
@Namespace private var namespace

GlassEffectContainer(spacing: 40.0) {
    HStack(spacing: 40.0) {
        Image(systemName: "scribble.variable")
            .glassEffect()
            .glassEffectID("pencil", in: namespace)

        if isExpanded {
            Image(systemName: "eraser.fill")
                .glassEffect()
                .glassEffectID("eraser", in: namespace)
        }
    }
}

Button("切換") {
    withAnimation { isExpanded.toggle() }
}
.buttonStyle(.glass)
```

### UIKit 整合

```swift
let glassEffect = UIGlassEffect()
glassEffect.tintColor = UIColor.systemBlue.withAlphaComponent(0.3)
glassEffect.isInteractive = true

let visualEffectView = UIVisualEffectView(effect: glassEffect)
visualEffectView.layer.cornerRadius = 20
visualEffectView.clipsToBounds = true  // UIKit 必須設定
```

### WidgetKit 適配模式

```swift
struct MyWidgetView: View {
    @Environment(\.widgetRenderingMode) var renderingMode

    var body: some View {
        HStack {
            Text("標題").widgetAccentable()  // Accent 群組
            Text("說明")                     // Primary 群組（預設）
        }
    }
}
```

### 常見反模式（避免）

- 多個獨立 `.glassEffect()` 而不用 `GlassEffectContainer`
- 對每個視圖套用玻璃效果（保留給互動元素、工具列和卡片）
- UIKit 中使用圓角但忘記 `clipsToBounds = true`
- 在玻璃後方使用不透明背景（會破壞半透明效果）
