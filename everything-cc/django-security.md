# Django Security

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:django-security`

## 描述功能

Django 應用程式的全面安全指南，涵蓋認證與授權設定、CSRF 防護、SQL 注入防護、XSS 防護、安全部署設定、API 速率限制及安全事件記錄。

## 設計理念

安全是過程而非產品。Django 內建了許多安全機制（自動 HTML 跳脫、CSRF 保護、ORM 參數化查詢），但開發者必須正確設定才能發揮效用。遵循最小權限原則，並在多個層次建立防禦。

## 使用情境

- 設定 Django 認證與授權
- 實作使用者權限與角色
- 設定生產環境安全設定
- 審查 Django 應用程式的安全問題
- 將 Django 應用程式部署至生產環境

## 使用範例

### 生產環境設定

```python
# settings/production.py
DEBUG = False  # 關鍵：生產環境絕不用 True

ALLOWED_HOSTS = os.environ.get('ALLOWED_HOSTS', '').split(',')

# 安全 Headers
SECURE_SSL_REDIRECT = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SECURE_HSTS_SECONDS = 31536000  # 1 年
SECURE_HSTS_INCLUDE_SUBDOMAINS = True
SECURE_HSTS_PRELOAD = True
SECURE_CONTENT_TYPE_NOSNIFF = True
X_FRAME_OPTIONS = 'DENY'

SECRET_KEY = os.environ.get('DJANGO_SECRET_KEY')
if not SECRET_KEY:
    raise ImproperlyConfigured('DJANGO_SECRET_KEY 環境變數為必填')
```

### 自訂使用者模型

```python
class User(AbstractUser):
    email = models.EmailField(unique=True)
    USERNAME_FIELD = 'email'  # 用 email 作為帳號
    REQUIRED_FIELDS = ['username']
```

### SQL 注入防護

```python
# 好：Django ORM 自動跳脫參數
def get_user(username):
    return User.objects.get(username=username)  # 安全

# 好：使用參數化 raw()
def search_users(query):
    return User.objects.raw('SELECT * FROM users WHERE username = %s', [query])

# 不好：直接插入使用者輸入
def get_user_bad(username):
    return User.objects.raw(f'SELECT * FROM users WHERE username = {username}')  # 有漏洞！
```

### XSS 防護

```django
{# Django 預設自動跳脫變數 - 安全 #}
{{ user_input }}  {# 已跳脫 HTML #}

{# 只對受信任的內容標記為安全 #}
{{ trusted_html|safe }}  {# 未跳脫 #}
```

```python
from django.utils.html import format_html, escape

# 好：先跳脫再標記為安全
def greet_user(username):
    return format_html('<span class="user">{}</span>', escape(username))
```

### 自訂 DRF 權限

```python
class IsOwnerOrReadOnly(permissions.BasePermission):
    def has_object_permission(self, request, view, obj):
        if request.method in permissions.SAFE_METHODS:
            return True
        return obj.author == request.user
```

### API 速率限制

```python
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.AnonRateThrottle',
        'rest_framework.throttling.UserRateThrottle'
    ],
    'DEFAULT_THROTTLE_RATES': {
        'anon': '100/day',
        'user': '1000/day',
    }
}
```

### 安全快速檢查清單

| 檢查項目 | 說明 |
|---------|------|
| `DEBUG = False` | 生產環境絕不使用 DEBUG |
| 僅 HTTPS | 強制 SSL，安全 Cookie |
| 強密鑰 | 使用環境變數存放 SECRET_KEY |
| CSRF 保護 | Django 預設啟用，不要停用 |
| XSS 防護 | Django 自動跳脫，不對使用者輸入使用 `\|safe` |
| SQL 注入 | 使用 ORM，不要在查詢中串接字串 |
| 檔案上傳 | 驗證檔案類型和大小 |
| 速率限制 | 對 API 端點進行節流 |
| 安全 Headers | CSP、X-Frame-Options、HSTS |
| 記錄 | 記錄安全事件 |
