# Laravel Security（Laravel 安全最佳實踐）

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:laravel-security`

## 描述功能

提供 Laravel 應用程式的全面安全防護指南，涵蓋身份驗證/授權、輸入驗證、CSRF 防護、批量賦值保護、檔案上傳安全、密鑰管理、速率限制及安全部署設定。

## 設計理念

- **縱深防禦（Defense in Depth）**：多層保護，Middleware → Gate/Policy → Form Request → 加密。
- **最小權限原則**：明確授權每個操作，預設拒絕。
- **絕不信任外部輸入**：所有使用者輸入必須在 Form Request 中驗證，再傳遞給服務層。
- **敏感資料保護**：日誌中不記錄密碼、Token 或完整卡號。

## 使用情境

- 加入身份驗證或授權功能
- 處理使用者輸入和檔案上傳
- 建立新的 API 端點
- 管理密鑰和環境設定
- 強化生產環境部署

## 使用範例

### 核心安全設定

```
APP_DEBUG=false                    # 生產環境必須關閉
SESSION_SECURE_COOKIE=true         # HTTPS 限定
SESSION_SAME_SITE=lax              # 防止 CSRF
SESSION_HTTP_ONLY=true             # 防止 JS 存取 Session
```

### Sanctum API 認證

```php
Route::middleware('auth:sanctum')->get('/me', function (Request $request) {
    return $request->user();
});
```

### 密碼安全

```php
$validated = $request->validate([
    'password' => ['required', 'string',
        Password::min(12)->letters()->mixedCase()->numbers()->symbols()
    ],
]);
$user->update(['password' => Hash::make($validated['password'])]);
```

### Policy 授權

```php
// 在控制器中強制授權
$this->authorize('update', $project);

// 在路由層強制授權
Route::put('/projects/{project}', [ProjectController::class, 'update'])
    ->middleware(['auth:sanctum', 'can:update,project']);
```

### SQL Injection 預防

```php
// 使用參數綁定，不要拼接字串
DB::select('select * from users where email = ?', [$email]);
```

### 檔案上傳安全

```php
final class UploadInvoiceRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'invoice' => ['required', 'file', 'mimes:pdf', 'max:5120'],
        ];
    }
}

// 儲存到非公開磁碟
$path = $request->file('invoice')->store('invoices', 'local');
```

### 速率限制（登入端點）

```php
RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(5)->by($request->ip()),
        Limit::perMinute(5)->by(strtolower((string) $request->input('email'))),
    ];
});
```

### 安全標頭 Middleware

```php
final class SecurityHeaders
{
    public function handle(Request $request, \Closure $next): Response
    {
        $response = $next($request);
        $response->headers->add([
            'Content-Security-Policy' => "default-src 'self'",
            'Strict-Transport-Security' => 'max-age=31536000',
            'X-Frame-Options' => 'DENY',
            'X-Content-Type-Options' => 'nosniff',
        ]);
        return $response;
    }
}
```

### 加密敏感欄位

```php
protected $casts = [
    'api_token' => 'encrypted',
];
```

### 簽名 URL（防竄改暫時連結）

```php
$url = URL::temporarySignedRoute(
    'downloads.invoice',
    now()->addMinutes(15),
    ['invoice' => $invoice->id]
);
```

### 日誌隱私保護

```php
Log::info('User updated profile', [
    'user_id' => $user->id,
    'email'   => '[REDACTED]',
    'token'   => '[REDACTED]',
]);
```
