# Laravel Patterns（Laravel 架構設計模式）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:laravel-patterns`

## 描述功能

提供 Laravel 生產級架構模式，涵蓋路由設計、控制器、Eloquent ORM、服務層、佇列（Queue）、事件（Event）、快取（Cache）及 API Resources，用於建立可擴展、可維護的應用程式。

## 設計理念

- **分層架構清晰**：控制器（Controller）→ 服務/動作（Service/Action）→ 模型（Model），每層職責明確。
- **控制器精簡（Thin Controllers）**：控制器只負責接收請求、呼叫服務、回傳回應；業務邏輯不在控制器中。
- **明確依賴注入**：在 Service Provider 中將介面綁定到實作，依賴關係清晰可追蹤。
- **IO 密集工作進佇列**：慢速工作（報表、匯出、Webhook）使用 Job 非同步處理，讀取密集查詢使用快取。

## 使用情境

- 建立 Laravel 網站應用或 API
- 規劃控制器、服務層和領域邏輯的結構
- 使用 Eloquent 模型和關聯
- 設計具有資源轉換和分頁的 API
- 加入佇列、事件、快取和背景任務

## 使用範例

### 推薦目錄結構

```
app/
├── Actions/          # 單一職責用例
├── Http/
│   ├── Controllers/  # 薄控制器
│   ├── Requests/     # Form Request 驗證
│   └── Resources/    # API 資源轉換
├── Jobs/             # 佇列任務
├── Models/           # Eloquent 模型
├── Policies/         # 授權策略
└── Services/         # 協調領域服務
```

### 控制器 → 服務 → 動作

```php
final class CreateOrderAction
{
    public function __construct(private OrderRepository $orders) {}

    public function handle(CreateOrderData $data): Order
    {
        return $this->orders->create($data);
    }
}

final class OrdersController extends Controller
{
    public function __construct(private CreateOrderAction $createOrder) {}

    public function store(StoreOrderRequest $request): JsonResponse
    {
        $order = $this->createOrder->handle($request->toDto());
        return response()->json([
            'success' => true,
            'data' => OrderResource::make($order),
            'error' => null,
            'meta' => null,
        ], 201);
    }
}
```

### 路由設定（含範圍綁定防止跨租戶存取）

```php
Route::middleware('auth:sanctum')->prefix('conversations')->group(function () {
    Route::post('/', [ConversationController::class, 'store']);

    Route::scopeBindings()->group(function () {
        Route::get('/{conversation}', [ConversationController::class, 'show']);
        Route::post('/{conversation}/messages', [MessageController::class, 'store']);
    });
});
```

### Eloquent 模型設計

```php
final class Project extends Model
{
    use HasFactory, SoftDeletes;

    protected $fillable = ['name', 'owner_id', 'status'];
    protected $casts = [
        'status' => ProjectStatus::class,
        'archived_at' => 'datetime',
    ];

    public function owner(): BelongsTo
    {
        return $this->belongsTo(User::class, 'owner_id');
    }

    public function scopeActive(Builder $query): Builder
    {
        return $query->whereNull('archived_at');
    }
}
```

### 避免 N+1 查詢

```php
$orders = Order::query()
    ->with(['customer', 'items.product'])
    ->latest()
    ->paginate(25);
```

### Form Request 驗證（含 DTO 轉換）

```php
final class StoreOrderRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()?->can('create', Order::class) ?? false;
    }

    public function rules(): array
    {
        return [
            'customer_id' => ['required', 'integer', 'exists:customers,id'],
            'items'        => ['required', 'array', 'min:1'],
            'items.*.sku'  => ['required', 'string'],
        ];
    }

    public function toDto(): CreateOrderData
    {
        return new CreateOrderData(
            customerId: (int) $this->validated('customer_id'),
            items: $this->validated('items'),
        );
    }
}
```

### API 回應統一格式

```php
return response()->json([
    'success' => true,
    'data'    => ProjectResource::collection($projects->items()),
    'error'   => null,
    'meta'    => [
        'page'     => $projects->currentPage(),
        'per_page' => $projects->perPage(),
        'total'    => $projects->total(),
    ],
]);
```
