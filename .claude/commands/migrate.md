# /migrate - マイグレーション実行

マイグレーションを安全に実行するワークフロー。

## 実行手順
1. `php artisan migrate:status` で現状確認
2. `php artisan migrate` を実行
3. `php artisan test --filter=Migration` でテスト
4. 問題があれば `php artisan migrate:rollback` で戻す

## 注意事項
- 本番環境での実行前に必ずバックアップを取得
- マイグレーションの順序に注意（外部キー参照）
- ロールバックもテストして動作確認すること
