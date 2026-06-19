# /test - テスト実行

Laravelプロジェクトのテスト実行ガイド。

## 実行方法
```bash
# 全テスト実行
php artisan test

# 特定のテストクラスを実行
php artisan test --filter=UserTest

# Feature テストのみ実行
php artisan test tests/Feature

# Unit テストのみ実行
php artisan test tests/Unit

# 詳細出力
php artisan test --verbose

# カバレッジ出力
php artisan test --coverage
```

## テスト設計方針
- Feature Test: エンドポイント・HTTP通信・DBアクセス
- Unit Test: ビジネスロジック・個別メソッド
- ファクトリーで必ずテストデータを用意
- Pest形式を使用
