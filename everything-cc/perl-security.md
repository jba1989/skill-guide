# Perl 安全模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:perl-security`

## 描述功能

提供完整的 Perl 應用程式安全指南，涵蓋 Taint 模式、輸入驗證、安全的程序執行、DBI 參數化查詢、Web 安全（XSS/SQLi/CSRF），以及 perlcritic 安全政策設定。

## 設計理念

- 從輸入邊界開始進行 Taint 感知處理，向外延伸到檔案系統、程序執行和資料庫查詢
- 使用白名單（Allowlist）驗證，而非黑名單（Blocklist）
- 永遠使用 DBI 參數化查詢（Placeholder），禁止字串插入 SQL
- 所有輸出都必須針對其使用情境進行編碼

## 使用情境

- 在 Perl 應用程式中處理使用者輸入
- 建構 Perl Web 應用程式（CGI、Mojolicious、Dancer2、Catalyst）
- 審查 Perl 程式碼中的安全漏洞
- 以使用者提供的路徑進行檔案操作
- 從 Perl 執行系統指令
- 撰寫 DBI 資料庫查詢

## 使用範例

### Taint 模式

```perl
#!/usr/bin/perl -T
use v5.36;

# 清理 PATH（在 Taint 模式下必須）
$ENV{PATH} = '/usr/local/bin:/usr/bin:/bin';
delete @ENV{qw(IFS CDPATH ENV BASH_ENV)};

# 正確的 Untaint 方式（使用特定正則）
sub untaint_username($input) {
    if ($input =~ /^([a-zA-Z0-9_]{3,30})$/) {
        return $1;  # $1 是已解除 Taint 的資料
    }
    die "Invalid username\n";
}
```

### SQL 注入防護

```perl
# 好：參數化查詢
sub find_user($dbh, $email) {
    my $sth = $dbh->prepare('SELECT * FROM users WHERE email = ?');
    $sth->execute($email);
    return $sth->fetchrow_hashref;
}

# 壞：字串插入 SQL（SQL 注入漏洞！）
sub bad_find($dbh, $email) {
    my $sth = $dbh->prepare("SELECT * FROM users WHERE email = '$email'");
    $sth->execute;  # 危險！
}
```

### 安全的程序執行

```perl
# 好：串列形式（無 Shell 插入）
system('grep', '-r', $user_pattern, '/var/log/app/');

# 壞：字串形式（Shell 注入！）
system("grep -r '$pattern' /var/log/app/");  # 危險！
```

### XSS 防護

```perl
use HTML::Entities qw(encode_entities);

# 好：對 HTML 輸出進行編碼
sub safe_html($user_input) {
    return encode_entities($user_input);
}
```

### 安全快速檢查清單

| 檢查項目 | 驗證內容 |
|---------|---------|
| Taint 模式 | CGI/Web 腳本加上 `-T` 旗標 |
| 輸入驗證 | 白名單模式、長度限制 |
| 檔案操作 | 三參數 open、路徑遍歷檢查 |
| 程序執行 | 串列形式 system、無 Shell 插入 |
| SQL 查詢 | DBI Placeholder，永不插入字串 |
| HTML 輸出 | `encode_entities()`、模板自動逸脫 |
| CSRF Token | 在狀態變更請求中產生並驗證 |
| Session 設定 | Secure、HttpOnly、SameSite Cookie |
| HTTP 標頭 | CSP、X-Frame-Options、HSTS |
| 相依套件 | 鎖定版本、已審查的模組 |
