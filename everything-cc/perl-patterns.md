# 現代 Perl 開發模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:perl-patterns`

## 描述功能

提供 Perl 5.36+ 的慣用語法（Idioms）、最佳實踐與規範，用於建構穩固且易於維護的 Perl 應用程式。涵蓋 `v5.36` 語法糖、副程式簽名、現代 OO（Moo/Moose）、正規表達式、檔案 I/O 與模組化組織。

## 設計理念

- 使用 `use v5.36` 取代舊有樣板（自動啟用 strict、warnings 及副程式簽名）
- 優先採用 CPAN 的成熟模組，而非自行實作
- 清晰、可讀、安全的程式碼優先於聰明的技巧
- 透過 Moo 或原生 `class` 語法實現現代物件導向

## 使用情境

- 撰寫新的 Perl 程式或模組
- 審查 Perl 程式碼的慣用語法符合度
- 將舊有（pre-5.36）Perl 重構為現代標準
- 設計 Perl 模組架構
- 從 5.36 以前版本遷移至現代 Perl

## 使用範例

### 現代 Perl 語法

```perl
# 好：現代前置宣告
use v5.36;

# 副程式簽名（含預設值）
sub connect_db($host, $port = 5432, $timeout = 30) {
    return DBI->connect("dbi:Pg:host=$host;port=$port", undef, undef, {
        RaiseError => 1,
        PrintError => 0,
    });
}
```

### 現代 OO（使用 Moo）

```perl
package User;
use Moo;
use Types::Standard qw(Str Int ArrayRef);

has name  => (is => 'ro', isa => Str, required => 1);
has email => (is => 'ro', isa => Str, required => 1);
has age   => (is => 'ro', isa => Int, default  => sub { 0 });

sub is_admin($self) {
    return grep { $_ eq 'admin' } $self->roles->@*;
}

1;
```

### 錯誤處理

```perl
use v5.36;
use Try::Tiny;

sub fetch_user($id) {
    my $user = try {
        $db->resultset('User')->find($id)
            // die "User $id not found\n";
    }
    catch {
        warn "Failed to fetch user $id: $_";
        undef;
    };
    return $user;
}
```

### 現代 vs 舊有慣用語對照

| 舊有模式 | 現代替代 |
|---------|---------|
| `use strict; use warnings;` | `use v5.36;` |
| `my ($x, $y) = @_;` | `sub foo($x, $y) { ... }` |
| `@{ $ref }` | `$ref->@*` |
| `open FH, "< $file"` | `open my $fh, '<:encoding(UTF-8)', $file` |
| Blessed hashref | `Moo` class 含型別 |
| `$1, $2, $3` | `$+{name}`（具名捕獲） |
| `eval { }; if ($@)` | `Try::Tiny` 或原生 `try/catch` |
| 手動檔案操作 | `Path::Tiny` |

### 要避免的反模式

```perl
# 1. 兩參數 open（安全風險）
open FH, $filename;  # 絕對不要

# 2. 間接物件語法
my $obj = new Foo(bar => 1);    # 錯誤
my $obj = Foo->new(bar => 1);   # 正確

# 3. 停用 strict refs
no strict 'refs';  # 幾乎永遠是錯誤的做法
```
