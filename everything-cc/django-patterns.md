# Django Patterns

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:django-patterns`

## 描述功能

生產級 Django 架構模式，涵蓋 REST API 設計（DRF）、ORM 最佳實踐、快取策略、訊號、中介軟體及可擴展的 Django 應用程式設計，適合建立大型且易維護的 Django 應用。

## 設計理念

組織優先於簡潔：使用分割設定、Service Layer 分離業務邏輯、自訂 QuerySet 封裝查詢邏輯、透過 `select_related`/`prefetch_related` 防止 N+1 查詢問題。生產應用中結構和組織比精簡的程式碼更重要。

## 使用情境

- 建立 Django 網頁應用程式
- 設計 Django REST Framework API
- 使用 Django ORM 和模型
- 設定 Django 專案結構
- 實作快取、訊號、中介軟體

## 使用範例

### 推薦目錄結構

```
myproject/
├── config/
│   ├── settings/
│   │   ├── base.py        # 基礎設定
│   │   ├── development.py # 開發設定
│   │   ├── production.py  # 生產設定
│   │   └── test.py        # 測試設定
│   ├── urls.py
│   └── wsgi.py
└── apps/
    ├── users/
    │   ├── models.py
    │   ├── views.py
    │   ├── serializers.py
    │   ├── services.py    # 業務邏輯層
    │   └── tests/
    └── products/
```

### 自訂 QuerySet（防止 N+1）

```python
class ProductQuerySet(models.QuerySet):
    def active(self):
        return self.filter(is_active=True)

    def with_category(self):
        return self.select_related('category')  # 避免 N+1

    def with_tags(self):
        return self.prefetch_related('tags')  # 多對多優化

class Product(models.Model):
    objects = ProductQuerySet.as_manager()

# 使用方式
Product.objects.active().with_category().in_stock()
```

### Service Layer 模式

```python
# apps/orders/services.py
class OrderService:
    @staticmethod
    @transaction.atomic
    def create_order(user, cart: Cart) -> Order:
        order = Order.objects.create(user=user, total_price=cart.total_price)
        for item in cart.items.all():
            OrderItem.objects.create(
                order=order,
                product=item.product,
                quantity=item.quantity,
                price=item.product.price
            )
        cart.items.all().delete()
        return order
```

### ViewSet 模式（DRF）

```python
class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.select_related('category').prefetch_related('tags')
    filter_backends = [DjangoFilterBackend, filters.SearchFilter, filters.OrderingFilter]
    search_fields = ['name', 'description']

    def get_serializer_class(self):
        if self.action == 'create':
            return ProductCreateSerializer
        return ProductSerializer

    @action(detail=False, methods=['get'])
    def featured(self, request):
        featured = self.queryset.filter(is_featured=True)[:10]
        serializer = self.get_serializer(featured, many=True)
        return Response(serializer.data)
```

### 快取策略

```python
from django.core.cache import cache

def get_featured_products():
    cache_key = 'featured_products'
    products = cache.get(cache_key)
    if products is None:
        products = list(Product.objects.filter(is_featured=True))
        cache.set(cache_key, products, timeout=60 * 15)  # 15 分鐘
    return products
```

### 常用模式速查

| 模式 | 說明 |
|------|------|
| 分割設定 | 分開開發/生產/測試設定 |
| 自訂 QuerySet | 可重複使用的查詢方法 |
| Service Layer | 業務邏輯分離 |
| select_related | 外鍵查詢優化 |
| prefetch_related | 多對多查詢優化 |
| 快取優先 | 快取昂貴的操作 |
| 訊號 | 事件驅動的動作 |
| 中介軟體 | 請求/回應處理 |
