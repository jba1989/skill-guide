# Deployment Patterns

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:deployment-patterns`

## 描述功能

生產部署工作流程與 CI/CD 最佳實踐，涵蓋部署策略（滾動、藍綠、金絲雀）、Docker 多階段建置、健康檢查、回滾策略及生產就緒檢查清單。

## 設計理念

以可靠性與可回滾性為核心：每次部署都有明確的回滾方案，健康檢查確保流量只路由至健康實例，環境設定在啟動時驗證（快速失敗），Docker 多階段建置最小化生產映像大小。

## 使用情境

- 設定 CI/CD 管線
- 將應用程式容器化
- 規劃部署策略（藍綠、金絲雀、滾動）
- 實作健康檢查和就緒探針
- 準備生產發布
- 設定環境特定配置

## 使用範例

### 部署策略比較

| 策略 | 優點 | 缺點 | 適用情境 |
|------|------|------|---------|
| 滾動部署 | 零停機，逐步推出 | 新舊版本同時運行，需向後相容 | 標準部署 |
| 藍綠部署 | 即時回滾，乾淨切換 | 需要 2 倍基礎設施 | 關鍵服務 |
| 金絲雀部署 | 用真實流量測試，可提前發現問題 | 需要流量分割基礎設施 | 高流量服務、風險變更 |

### Docker 多階段建置（Node.js）

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --production=false

FROM node:22-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build && npm prune --production

FROM node:22-alpine AS runner
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001
USER appuser
COPY --from=builder --chown=appuser:appgroup /app/node_modules ./node_modules
COPY --from=builder --chown=appuser:appgroup /app/dist ./dist
ENV NODE_ENV=production
EXPOSE 3000
HEALTHCHECK --interval=30s --timeout=3s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### 健康檢查端點

```typescript
app.get("/health", (req, res) => {
  res.status(200).json({ status: "ok" });
});

app.get("/health/detailed", async (req, res) => {
  const checks = {
    database: await checkDatabase(),
    redis: await checkRedis(),
  };
  const allHealthy = Object.values(checks).every(c => c.status === "ok");
  res.status(allHealthy ? 200 : 503).json({
    status: allHealthy ? "ok" : "degraded",
    timestamp: new Date().toISOString(),
    checks,
  });
});
```

### GitHub Actions CI/CD 管線

```yaml
name: CI/CD
on:
  push:
    branches: [main]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci && npm run lint && npm run typecheck && npm test
  build:
    needs: test
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: docker/build-push-action@v5
        with:
          push: true
          tags: ghcr.io/${{ github.repository }}:${{ github.sha }}
  deploy:
    needs: build
    environment: production
    steps:
      - name: Deploy to production
        run: echo "Deploying ${{ github.sha }}"
```

### 生產就緒檢查清單

**應用程式：**
- [ ] 所有測試通過（單元、整合、E2E）
- [ ] 程式碼或設定檔中無硬編碼密鑰
- [ ] 健康檢查端點回傳有意義的狀態

**基礎設施：**
- [ ] Docker 映像使用固定版本標籤
- [ ] 環境變數在啟動時驗證
- [ ] 設定資源限制（CPU、記憶體）

**安全性：**
- [ ] 相依套件已掃描 CVE
- [ ] 僅針對允許的 origin 設定 CORS
- [ ] 公開端點啟用速率限制
- [ ] 設定安全 headers（CSP、HSTS、X-Frame-Options）

**回滾方案：**
- [ ] 前一個映像/成品可用且有標籤
- [ ] 資料庫遷移向後相容
- [ ] 可用功能旗標在不部署的情況下停用新功能
