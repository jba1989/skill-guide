# Spring Boot 驗證循環

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:springboot-verification`

## 描述功能

提供 Spring Boot 專案在 PR 前、重大變更後和部署前的完整驗證循環，包含建置、靜態分析、測試與覆蓋率、安全掃描和差異審查。

## 設計理念

- 快速回饋勝過事後驚喜
- 保持閘門嚴格 — 在生產系統中將警告視為缺陷
- 六個驗證階段，每個階段有明確的通過/失敗標準
- 支援 Maven 和 Gradle 兩種建置工具

## 使用情境

- 為 Spring Boot 服務開啟 Pull Request 前
- 重大重構或依賴套件升級後
- 暫存或生產環境的部署前驗證
- 執行完整的建置 → Lint → 測試 → 安全掃描流程
- 驗證測試覆蓋率達到門檻

## 使用範例

### 完整驗證流程

**階段 1：建置**
```bash
mvn -T 4 clean verify -DskipTests
# 或
./gradlew clean assemble -x test
```
建置失敗則停止，先修復。

**階段 2：靜態分析**
```bash
mvn -T 4 spotbugs:check pmd:check checkstyle:check
```

**階段 3：測試 + 覆蓋率**
```bash
mvn -T 4 test
mvn jacoco:report   # 驗證 80%+ 覆蓋率
```

**階段 4：安全掃描**
```bash
# 相依套件 CVE
mvn org.owasp:dependency-check-maven:check

# 原始碼中的機密
grep -rn "password\s*=\s*\"" src/ --include="*.java"
grep -rn "sk-\|api_key\|secret" src/ --include="*.java"
```

**階段 5：Lint/格式化**
```bash
mvn spotless:apply
```

**階段 6：差異審查**
```bash
git diff --stat
git diff
```

差異審查清單：
- 沒有留下除錯日誌（`System.out`、無守衛的 `log.debug`）
- 有意義的錯誤和 HTTP 狀態碼
- 需要時有交易和驗證
- 設定變更已文件化

### 驗證報告範本

```
驗證報告
===================
建置：     [通過/失敗]
靜態：     [通過/失敗] (spotbugs/pmd/checkstyle)
測試：     [通過/失敗] (X/Y 通過，Z% 覆蓋率)
安全：     [通過/失敗] (CVE 發現：N 個)
差異：     [X 個檔案變更]

整體：     [準備好/尚未準備好]

待修復問題：
1. ...
2. ...
```

### 連續模式

在長時間 Session 中，每 30-60 分鐘或重大變更後重新執行各階段。保持簡短循環：`mvn -T 4 test` + spotbugs 提供快速回饋。
