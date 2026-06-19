---
name: artisan
description: Laravel Artisanコマンドによる開発効率化スキル
---

# Artisanコマンド活用スキル

## モデル・マイグレーション・コントローラー生成

```bash
# 全部同時生成（推奨）
php artisan make:model -mfsc User

# 個別生成
php artisan make:model User
php artisan make:migration create_users_table
php artisan make:factory UserFactory
php artisan make:seeder UserSeeder
php artisan make:controller UserController --api
```

## リソースクラス生成
```bash
php artisan make:resource UserResource
php artisan make:resource UserCollection
```

## FormRequest生成
```bash
php artisan make:request StoreUserRequest
php artisan make:request UpdateUserRequest
```

## ポリシー生成
```bash
php artisan make:policy UserPolicy --model=User
```

## イベント・リスナー生成
```bash
php artisan make:event UserCreated
php artisan make:listener SendWelcomeEmail --event=UserCreated
```

## Tinker（REPL）の活用
```bash
php artisan tinker

# 例：ユーザー数確認
User::count()

# 例：ファクトリーでテストデータ作成
User::factory(10)->create()
```

## その他の便利コマンド
```bash
php artisan route:list          # ルート一覧表示
php artisan db:seed             # シーダー実行
php artisan queue:work          # キュー処理
php artisan cache:clear         # キャッシュ削除
php artisan config:cache        # 設定キャッシュ化
```
