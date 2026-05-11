# Django TDD

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:django-tdd`

## 描述功能

使用 pytest-django、factory_boy 和 Django REST Framework 的測試驅動開發策略，涵蓋 TDD 方法論、模型測試、視圖測試、序列化器測試、API 測試、模擬外部服務及覆蓋率設定。

## 設計理念

測試是文件。好的測試說明程式碼應如何運作。保持測試簡單、可讀且易維護。使用 factory_boy 建立測試資料，使用 fixtures 消除重複，mock 外部依賴。絕對不要測試 Django 內部機制，信任框架。

## 使用情境

- 撰寫新的 Django 應用程式
- 實作 Django REST Framework API
- 測試 Django 模型、視圖和序列化器
- 為 Django 專案設定測試基礎設施

## 使用範例

### TDD 循環

```python
# 步驟 1：RED - 撰寫失敗的測試
def test_user_creation():
    user = User.objects.create_user(email='test@example.com', password='testpass123')
    assert user.email == 'test@example.com'
    assert user.check_password('testpass123')
    assert not user.is_staff

# 步驟 2：GREEN - 讓測試通過（建立 User 模型或 factory）
# 步驟 3：REFACTOR - 改進同時保持測試通過
```

### pytest 設定

```ini
# pytest.ini
[pytest]
DJANGO_SETTINGS_MODULE = config.settings.test
testpaths = tests
addopts = --reuse-db --nomigrations --cov=apps --cov-report=term-missing
```

### conftest.py fixtures

```python
@pytest.fixture
def user(db):
    return User.objects.create_user(email='test@example.com', password='testpass123')

@pytest.fixture
def authenticated_api_client(api_client, user):
    api_client.force_authenticate(user=user)
    return api_client
```

### Factory Boy

```python
class ProductFactory(factory.django.DjangoModelFactory):
    class Meta:
        model = Product

    name = factory.Faker('sentence', nb_words=3)
    price = fuzzy.FuzzyDecimal(10.00, 1000.00, 2)
    stock = fuzzy.FuzzyInteger(0, 100)
    is_active = True
    category = factory.SubFactory(CategoryFactory)
```

### DRF API 測試

```python
class TestProductAPI:
    def test_list_products(self, api_client, db):
        ProductFactory.create_batch(10)
        url = reverse('api:product-list')
        response = api_client.get(url)
        assert response.status_code == status.HTTP_200_OK
        assert response.data['count'] == 10

    def test_create_product_unauthorized(self, api_client, db):
        url = reverse('api:product-list')
        response = api_client.post(url, {'name': 'Test', 'price': '99.99'})
        assert response.status_code == status.HTTP_401_UNAUTHORIZED
```

### Mock 外部服務

```python
@patch('apps.payments.services.stripe')
def test_successful_payment(self, mock_stripe, client, user, product):
    mock_stripe.Charge.create.return_value = {
        'id': 'ch_123',
        'status': 'succeeded',
    }
    client.force_login(user)
    response = client.post(reverse('payments:process'), {
        'product_id': product.id,
        'token': 'tok_visa',
    })
    assert response.status_code == 302
    mock_stripe.Charge.create.assert_called_once()
```

### 覆蓋率目標

| 元件 | 目標覆蓋率 |
|------|----------|
| Models | 90%+ |
| Serializers | 85%+ |
| Views | 80%+ |
| Services | 90%+ |
| 整體 | 80%+ |

### 最佳實踐速查

| 要做 | 不要做 |
|------|--------|
| 使用 factory 而非手動建立物件 | 不要測試 Django 內部機制 |
| 每個測試只有一個斷言 | 不要忽略失敗的測試 |
| 描述性的測試名稱 | 不要讓測試互相依賴 |
| Mock 外部服務 | 不要過度 mock |
| 使用 fixtures 消除重複 | 不要使用生產資料庫 |
| 測試權限 | 不要測試私有方法 |
