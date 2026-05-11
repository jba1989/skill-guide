# Perl 測試模式

> **Plugin：** Everything Claude Code (ECC)
> **呼叫方式：** `/everything-claude-code:perl-testing`

## 描述功能

提供完整的 Perl 應用程式測試策略，使用 Test2::V0、Test::More、prove 執行器、Mocking 以及 Devel::Cover 覆蓋率工具，並遵循 TDD（測試驅動開發）方法論。

## 設計理念

- 遵循 RED-GREEN-REFACTOR 循環，先寫測試再實作
- 優先使用 Test2::V0 作為現代測試框架（比 Test::More 更豐富的斷言、更好的診斷輸出）
- 以 Subtest 組織相關測試、隔離狀態
- Mock 外部依賴（網路、資料庫、檔案系統），保持測試快速
- 目標覆蓋率 80% 以上

## 使用情境

- 撰寫新 Perl 程式碼（遵循 TDD：紅→綠→重構）
- 為 Perl 模組或應用程式設計測試套件
- 審查 Perl 測試覆蓋率
- 建立 Perl 測試基礎架構
- 從 Test::More 遷移至 Test2::V0
- 除錯失敗的 Perl 測試

## 使用範例

### TDD 工作流程

```perl
# 步驟 1：RED — 寫一個失敗的測試
use v5.36;
use Test2::V0;
use lib 'lib';
use Calculator;

subtest 'addition' => sub {
    my $calc = Calculator->new;
    is($calc->add(2, 3), 5, 'adds two numbers');
    is($calc->add(-1, 1), 0, 'handles negatives');
};

done_testing;
```

```perl
# 步驟 2：GREEN — 寫最小化實作
package Calculator;
use v5.36;
use Moo;

sub add($self, $a, $b) {
    return $a + $b;
}

1;
```

### Test2::V0 深度比較

```perl
use v5.36;
use Test2::V0;

# Hash Builder — 檢查部分結構
is(
    $user->to_hash,
    hash {
        field name  => 'Alice';
        field email => match(qr/\@example\.com$/);
        etc();
    },
    'user has expected fields'
);

# 測試例外
like(
    dies { divide(10, 0) },
    qr/Division by zero/,
    'dies on division by zero'
);

done_testing;
```

### 使用 Test::MockModule 進行 Mocking

```perl
use Test::MockModule;

subtest 'mock external API' => sub {
    my $mock = Test::MockModule->new('MyApp::API');

    $mock->mock(fetch_user => sub ($self, $id) {
        return { id => $id, name => 'Mock User' };
    });

    my $api = MyApp::API->new;
    my $user = $api->fetch_user(42);
    is($user->{name}, 'Mock User', 'returns mocked user');
    # Mock 在 $mock 超出作用域時自動還原
};
```

### 執行測試的 prove 指令

```bash
prove -l t/              # 執行所有測試
prove -lv t/             # 詳細輸出
prove -lv t/unit/user.t  # 執行特定測試
prove -lr t/             # 遞迴搜尋
prove -lr -j8 t/         # 平行執行（8 個工作）
```

### 覆蓋率報告

```bash
cover -test              # 基本覆蓋率報告
cover -report html       # HTML 報告
open cover_db/coverage.html
```
