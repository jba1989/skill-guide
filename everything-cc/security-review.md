# 安全審查

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:security-review`

## 描述功能

確保所有程式碼遵循安全最佳實踐並識別潛在漏洞的完整安全檢查清單與模式。涵蓋機密管理、輸入驗證、SQL 注入防護、XSS 防護、CSRF 保護、速率限制和依賴套件安全。

## 設計理念

- 安全不是可選項，一個漏洞可能危害整個平台
- 有疑問時，選擇更謹慎的方式
- 全面的清單驅動方法，確保沒有遺漏
- 在每次生產部署前執行安全審查

## 使用情境

- 實作認證或授權
- 處理使用者輸入或檔案上傳
- 建立新 API 端點
- 使用機密或憑證
- 實作付款功能
- 儲存或傳輸敏感資料
- 整合第三方 API

## 使用範例

### 1. 機密管理

```typescript
// 永遠不要硬編碼機密
// const apiKey = "sk-proj-xxxxx"

// 永遠要使用環境變數
const apiKey = process.env.OPENAI_API_KEY
if (!apiKey) {
  throw new Error('OPENAI_API_KEY not configured')
}
```

### 2. 輸入驗證（使用 Zod）

```typescript
import { z } from 'zod'

const CreateUserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(1).max(100),
  age: z.number().int().min(0).max(150)
})

export async function createUser(input: unknown) {
  const validated = CreateUserSchema.parse(input)
  return await db.users.create(validated)
}
```

### 3. SQL 注入防護

```typescript
// 永遠不要串接 SQL（危險！）
// const query = `SELECT * FROM users WHERE email = '${userEmail}'`

// 永遠使用參數化查詢
const { data } = await supabase
  .from('users')
  .select('*')
  .eq('email', userEmail)
```

### 4. 認證（httpOnly Cookie）

```typescript
// 錯誤：localStorage（容易受 XSS 攻擊）
// localStorage.setItem('token', token)

// 正確：httpOnly Cookie
res.setHeader('Set-Cookie',
  `token=${token}; HttpOnly; Secure; SameSite=Strict; Max-Age=3600`)
```

### 5. 速率限制

```typescript
const limiter = rateLimit({
  windowMs: 15 * 60 * 1000,  // 15 分鐘
  max: 100,                    // 每窗口 100 個請求
  message: 'Too many requests'
})
app.use('/api/', limiter)
```

### 部署前安全清單

- [ ] 無硬編碼機密，所有機密使用環境變數
- [ ] 所有使用者輸入已驗證
- [ ] 所有資料庫查詢使用參數化查詢
- [ ] 使用者內容已清理（XSS 防護）
- [ ] CSRF 保護已啟用
- [ ] Token 使用 httpOnly Cookie 儲存
- [ ] 敏感操作前有授權檢查
- [ ] 所有 API 端點有速率限制
- [ ] HTTPS 在生產環境強制執行
- [ ] CSP、X-Frame-Options 等安全標頭已設定
- [ ] 錯誤訊息不洩漏敏感資訊
- [ ] 日誌中不記錄密碼/Token
- [ ] 依賴套件已更新，無已知漏洞
- [ ] Supabase 啟用 Row Level Security（RLS）
- [ ] 檔案上傳有大小、類型驗證
