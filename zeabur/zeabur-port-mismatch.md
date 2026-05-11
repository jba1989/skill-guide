# Zeabur Port 不匹配問題

> **Plugin：** Zeabur
> **呼叫方式：** `/zeabur:zeabur-port-mismatch`

## 描述功能

診斷並修復 Zeabur 服務因 Port 設定不匹配造成的連線逾時或 502 Bad Gateway 錯誤。包含三種情境：Proxy 預期的 Port 與容器實際監聽的 Port 不一致、沒有 HTTP 監聽器的 Headless 服務，以及 TCP Port 轉發未啟用。

## 設計理念

Zeabur 的 HTTP 類型 Port 會透過反向代理（Ingress/Envoy）路由流量，而 TCP 類型 Port 讓客戶端直接連線。當 Template 宣告的 Port 與容器實際監聽的 Port 不同，或當非 HTTP 服務（如資料庫、代理伺服器）錯誤使用 HTTP 類型時，就會出現連線問題。修復方法是在 Template 中調整 Port 設定使其與容器實際 Port 一致。

## 使用情境

- 出現 `dial tcp 10.x.x.x:3000: i/o timeout` 等錯誤訊息
- 服務運行正常但瀏覽器顯示 502 Bad Gateway
- TCP 服務（資料庫、代理伺服器）無法從外部連線
- Port 轉發未生效

## 使用範例

**診斷 Port 問題**

```bash
# 查看 Port 轉發狀態
npx zeabur@latest service network --id SERVICE_ID

# 查看容器實際監聽的 Port
npx zeabur@latest service exec --id SERVICE_ID -- netstat -tlnp
```

**在 Template 中修正 Port**

```yaml
# 修正前（Template 宣告 3000，但容器實際監聽 80）
ports:
  - id: web
    port: 3000
    type: HTTP

# 修正後（與容器實際 Port 一致）
ports:
  - id: web
    port: 80
    type: HTTP
```

建議先查看官方 Dockerfile 的 `EXPOSE` 指令確認正確 Port。

**Headless 服務（無 HTTP 監聽器）的 502 問題**

當服務完全沒有 HTTP 監聽器（如後台工作者），但 Template 宣告了 HTTP Port，需加入輕量健康檢查服務：

```yaml
spec:
  source:
    image: myapp:latest
    command:
      - /bin/sh
      - -c
      - |
        python3 -c "
        from http.server import HTTPServer, BaseHTTPRequestHandler
        import json
        class H(BaseHTTPRequestHandler):
            def do_GET(self):
                self.send_response(200)
                self.send_header('Content-Type','application/json')
                self.end_headers()
                self.wfile.write(json.dumps({'status':'ok'}).encode())
            def log_message(self,*a): pass
        HTTPServer(('0.0.0.0', 8080), H).serve_forever()
        " &
        exec my-headless-app
```

**TCP Port 轉發未啟用**

```bash
# 查看 Port 轉發狀態
npx zeabur@latest service port-forward --id SERVICE_ID

# 啟用 Port 轉發
npx zeabur@latest service port-forward --id SERVICE_ID --enable

# 確認轉發端點
npx zeabur@latest service network --id SERVICE_ID
```
