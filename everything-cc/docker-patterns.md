# Docker Patterns

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:docker-patterns`

## 描述功能

Docker 和 Docker Compose 的本機開發、容器安全、網路設定、資料卷策略及多服務協調的最佳實踐，涵蓋開發環境與生產環境的完整設定模式。

## 設計理念

容器化的核心原則：每個容器一個程序、最小化生產映像（多階段建置）、非 root 使用者執行、使用固定版本標籤確保可重現性、在 Docker 網路內使用服務名稱進行服務探索。

## 使用情境

- 為本機開發設定 Docker Compose
- 設計多容器架構
- 排除容器網路或資料卷問題
- 審查 Dockerfile 的安全性和大小
- 從本機開發遷移到容器化工作流程

## 使用範例

### 標準 Web 應用程式 Stack

```yaml
# docker-compose.yml
services:
  app:
    build:
      context: .
      target: dev
    ports:
      - "3000:3000"
    volumes:
      - .:/app
      - /app/node_modules    # 匿名資料卷，保護容器依賴
    environment:
      - DATABASE_URL=postgres://postgres:postgres@db:5432/app_dev
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:16-alpine
    ports:
      - "5432:5432"
    environment:
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: app_dev
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    volumes:
      - redisdata:/data

volumes:
  pgdata:
  redisdata:
```

### 多階段 Dockerfile（開發 vs 生產）

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# 開發階段（熱重載）
FROM node:22-alpine AS dev
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
CMD ["npm", "run", "dev"]

# 生產階段（最小映像）
FROM node:22-alpine AS production
WORKDIR /app
RUN addgroup -g 1001 -S appgroup && adduser -S appuser -u 1001
USER appuser                      # 非 root 執行
COPY --from=build --chown=appuser:appgroup /app/dist ./dist
ENV NODE_ENV=production
HEALTHCHECK --interval=30s CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "dist/server.js"]
```

### 自訂網路（隔離 DB）

```yaml
services:
  frontend:
    networks:
      - frontend-net
  api:
    networks:
      - frontend-net
      - backend-net
  db:
    networks:
      - backend-net    # 只能從 api 存取，frontend 無法直接連線

networks:
  frontend-net:
  backend-net:
```

### 容器安全設定

```yaml
services:
  app:
    security_opt:
      - no-new-privileges:true
    read_only: true
    tmpfs:
      - /tmp
    cap_drop:
      - ALL
```

### .dockerignore

```
node_modules
.git
.env
.env.*
dist
coverage
*.log
```

### 常用除錯指令

```bash
docker compose logs -f app               # 追蹤 app 記錄
docker compose exec app sh               # 進入 app 容器
docker compose exec db psql -U postgres  # 連接 postgres
docker compose up --build                # 重新建置映像
docker system prune                      # 清除未使用的映像/容器
```

### 應避免的反模式

| 反模式 | 原因 |
|-------|------|
| 使用 `:latest` 標籤 | 無法重現建置 |
| 以 root 執行 | 安全風險 |
| 單一容器包含所有服務 | 違反單一責任原則 |
| 在 docker-compose.yml 中放密鑰 | 應使用 .env 檔案（加入 .gitignore） |
| 不使用資料卷存放資料 | 容器是短暫的，重啟後資料遺失 |
