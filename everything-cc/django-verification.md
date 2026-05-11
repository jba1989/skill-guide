# Django Verification

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:django-verification`

## 描述功能

Django 專案的完整驗證迴圈，在開 PR、重大變更後或部署前執行。涵蓋環境檢查、程式碼品質、遷移驗證、測試與覆蓋率、安全掃描、性能檢查、靜態資源及設定審查等 12 個階段。

## 設計理念

自動化驗證捕捉常見問題，但不能取代手動程式碼審查和在 Staging 環境中測試。每個階段都有明確的目標和報告格式，讓整個 Pipeline 的狀態一目了然。

## 使用情境

- 開啟 Django 專案的 Pull Request 前
- 重大模型變更、遷移更新或相依套件升級後
- Staging 或生產環境的預部署驗證
- 執行完整的環境 → Lint → 測試 → 安全 → 部署就緒 Pipeline
- 驗證遷移安全性和測試覆蓋率

## 使用範例

### 12 階段驗證流程

**第 1 階段：環境檢查**
```bash
python --version        # 確認 Python 版本
which python            # 確認虛擬環境
pip list --outdated     # 檢查過期套件
```

**第 2 階段：程式碼品質**
```bash
mypy . --config-file pyproject.toml   # 型別檢查
ruff check . --fix                     # Linting
black . --check                        # 格式化
isort . --check-only                   # Import 排序
python manage.py check --deploy        # Django 特定檢查
```

**第 3 階段：遷移驗證**
```bash
python manage.py showmigrations
python manage.py makemigrations --check
python manage.py migrate --plan
```

**第 4 階段：測試 + 覆蓋率**
```bash
pytest --cov=apps --cov-report=html --cov-report=term-missing --reuse-db
```

**第 5 階段：安全掃描**
```bash
pip-audit                           # 相依套件漏洞
safety check --full-report
bandit -r . -f json -o bandit-report.json
gitleaks detect --source . --verbose
python manage.py check --deploy
```

**第 6 階段：Django 管理指令**
```bash
python manage.py check
python manage.py collectstatic --noinput --clear
```

### 驗證報告範本

```
DJANGO VERIFICATION REPORT
==========================

第 1 階段：環境檢查
  ✓ Python 3.11.5
  ✓ 虛擬環境啟用中
  ✓ 所有環境變數已設定

第 4 階段：測試 + 覆蓋率
  測試：247 通過，0 失敗，5 跳過
  覆蓋率：
    整體：87%
    users：92%
    products：89%

第 5 階段：安全掃描
  ✗ pip-audit：發現 2 個漏洞（需修復）
  ✓ bandit：無安全問題
  ✓ 未偵測到密鑰
  ✓ DEBUG = False

建議：⚠️ 部署前請修復 pip-audit 漏洞
```

### 部署前檢查清單

- [ ] 所有測試通過
- [ ] 覆蓋率 ≥ 80%
- [ ] 無安全漏洞
- [ ] 無未套用的遷移
- [ ] 生產設定中 DEBUG = False
- [ ] SECRET_KEY 正確設定
- [ ] ALLOWED_HOSTS 設定正確
- [ ] 已啟用資料庫備份
- [ ] 靜態檔案已收集並提供服務
- [ ] 已設定錯誤監控（Sentry 等）
- [ ] 已設定 HTTPS/SSL

### GitHub Actions 持續整合

```yaml
name: Django Verification
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Install dependencies
        run: pip install -r requirements.txt ruff black mypy pytest pytest-django pytest-cov bandit
      - name: Code quality
        run: ruff check . && black . --check && mypy .
      - name: Security scan
        run: bandit -r . && pip-audit
      - name: Run tests
        env:
          DATABASE_URL: postgres://postgres:postgres@localhost:5432/test
          DJANGO_SECRET_KEY: test-secret-key
        run: pytest --cov=apps --cov-report=xml
```
