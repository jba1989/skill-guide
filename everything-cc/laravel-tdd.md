# Laravel TDD（Laravel 測試驅動開發）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:laravel-tdd`

## 描述功能

提供 Laravel 應用程式的測試驅動開發工作流程，使用 PHPUnit 和 Pest，涵蓋工廠（Factory）、資料庫測試、假物件（Fake）及覆蓋率目標，要求單元測試加功能測試達到 80%+ 覆蓋率。

## 設計理念

- **Red-Green-Refactor 循環**：先寫失敗測試，再實作最小變更通過，最後在綠燈下重構。
- **測試分層**：Unit（純 PHP 類別）、Feature（HTTP 端點、認證、驗證）、Integration（資料庫 + 佇列 + 外部邊界）。
- **預設 Pest**：新專案優先使用 Pest；如果既有專案已標準化 PHPUnit 則使用 PHPUnit。
- **測試隔離**：使用 `RefreshDatabase` 保持每次測試的乾淨狀態。

## 使用情境

- Laravel 的新功能或端點
- 錯誤修復或重構
- 測試 Eloquent 模型、Policy、Job 和通知
- 需要為既有專案補充測試覆蓋率

## 使用範例

### Pest 功能測試

```php
uses(RefreshDatabase::class);

test('owner can create project', function () {
    $user = User::factory()->create();

    $response = actingAs($user)->postJson('/api/projects', [
        'name' => 'New Project',
    ]);

    $response->assertCreated();
    assertDatabaseHas('projects', ['name' => 'New Project']);
});

test('projects index returns paginated results', function () {
    $user = User::factory()->create();
    Project::factory()->count(3)->for($user)->create();

    $response = actingAs($user)->getJson('/api/projects');

    $response->assertOk();
    $response->assertJsonStructure(['success', 'data', 'error', 'meta']);
});
```

### PHPUnit 功能測試

```php
final class ProjectControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_owner_can_create_project(): void
    {
        $user = User::factory()->create();
        $response = $this->actingAs($user)->postJson('/api/projects', [
            'name' => 'New Project',
        ]);
        $response->assertCreated();
        $this->assertDatabaseHas('projects', ['name' => 'New Project']);
    }
}
```

### 資料庫策略選擇

| 策略 | 適用場景 |
|------|---------|
| `RefreshDatabase` | 大多數功能/整合測試（預設） |
| `DatabaseTransactions` | Schema 已遷移，只需要每次測試回滾 |
| `DatabaseMigrations` | 每次測試都需要完整的 migrate fresh |

### Fake 替代側效應

```php
// 測試佇列任務
Queue::fake();
dispatch(new SendOrderConfirmation($order->id));
Queue::assertPushed(SendOrderConfirmation::class);

// 測試通知
Notification::fake();
$user->notify(new InvoiceReady($invoice));
Notification::assertSentTo($user, InvoiceReady::class);

// 測試郵件
Mail::fake();

// 測試事件
Event::fake();
```

### Sanctum 認證測試

```php
Sanctum::actingAs($user);
$response = $this->getJson('/api/projects');
$response->assertOk();
```

### 授權測試

```php
$this->assertTrue(Gate::forUser($user)->allows('update', $project));
$this->assertFalse(Gate::forUser($otherUser)->allows('update', $project));
```

### Inertia.js 功能測試

```php
$response->assertInertia(fn (AssertableInertia $page) => $page
    ->component('Dashboard')
    ->where('user.id', $user->id)
    ->has('projects')
);
```

### 測試設定（`phpunit.xml`）

```xml
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>
```

### 測試指令

```bash
php artisan test                          # 執行所有測試
vendor/bin/pest                           # 使用 Pest 執行
XDEBUG_MODE=coverage php artisan test --coverage  # CI 覆蓋率報告
```
