---
name: feature
description: Laravelで新機能を実装する標準ワークフロー
disable-model-invocation: true
---

# 機能実装ワークフロー

以下の手順で機能を実装してください: $ARGUMENTS

## ステップ 1: モデル・マイグレーション・関連ファイル生成
```bash
php artisan make:model -mfsc [Name]
```
これで以下が生成されます：
- モデルクラス
- マイグレーションファイル
- ファクトリー
- シーダー
- リソースコントローラー

## ステップ 2: マイグレーションファイル設計・実装
`database/migrations/` のファイルを編集：
- テーブル名をkeab-case（例：user_profiles）
- 必要なカラムを定義
- インデックス・外部キーを設定
- タイムスタンプは `$table->timestamps()` を使用

## ステップ 3: Eloquentモデル実装
`app/Models/[Name].php` を編集：
```php
declare(strict_types=1);

protected $fillable = ['name', 'email']; // マスアサインメント許可属性
public function users() { return $this->hasMany(User::class); }
public function scopeActive($query) { return $query->where('active', true); }
```

## ステップ 4: FormRequestでバリデーション実装
```bash
php artisan make:request Store[Name]Request
php artisan make:request Update[Name]Request
```

`app/Http/Requests/Store[Name]Request.php`：
```php
public function rules(): array
{
    return ['name' => 'required|string|max:255'];
}
```

## ステップ 5: Serviceクラスにビジネスロジック記述
`app/Services/[Name]Service.php` を作成：
```php
declare(strict_types=1);

namespace App\Services;

class UserService
{
    public function create(array $data): User { /* */ }
    public function update(User $user, array $data): User { /* */ }
    public function delete(User $user): bool { /* */ }
}
```

## ステップ 6: ControllerでServiceを呼び出し
`app/Http/Controllers/[Name]Controller.php`：
```php
declare(strict_types=1);

public function store(Store[Name]Request $request)
{
    $[name] = $this->service->create($request->validated());
    return new [Name]Resource($[name]);
}
```

## ステップ 7: ルーティング追加
`routes/api.php`：
```php
Route::apiResource('users', UserController::class);
```

## ステップ 8: Feature Testを作成・確認
```bash
php artisan test --filter=[Name]Test
```

`tests/Feature/[Name]Test.php`：
```php
public function test_can_create_user()
{
    $response = $this->postJson('/api/users', ['name' => 'John']);
    $response->assertCreated();
}
```

## ステップ 9: コード整形・最終確認
```bash
./vendor/bin/pint
php artisan test --filter=[Name]Test
```

## チェックリスト
- [ ] マイグレーションはロールバック可能か確認
- [ ] $fillableに必要な属性がすべて記載されているか
- [ ] バリデーションルールは適切か
- [ ] テストは最低限のカバレッジがあるか
- [ ] `./vendor/bin/pint` を実行したか
- [ ] APIレスポンスはResourceで統一されているか
