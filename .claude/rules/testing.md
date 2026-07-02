# テスト方針

## 構造

```
tests/
├── Unit/         # クラス単体テスト
│   ├── Requests/ # app/Http/Requests/ の構成に合わせる
│   │
│   ├── UseCase/  # app/UseCase/ の構成に合わせる
│   │
│   └── Services/ # app/Services/ の構成に合わせる
│
└── Feature/      # HTTPから通したE2Eテスト app/Http/Controllers の構成に合わせる
```

## 各層のテスト方針

| | Unit/Requests | Unit/UseCase | Unit/Services | Feature |
|---|---|---|---|---|
| 目的 | バリデーション・Form生成の検証 | オーケストレーションの検証 | ビジネスロジックの検証 | HTTPから通したE2E検証 |
| 確認項目 | ルールの正常系・異常系・toForm()の生成結果 | 依存の呼び出し順・引数・イベント発火 | 正常系・異常系の全パターン | ステータスコード・JSONレスポンス・DB状態 |

## Unit テスト規約

**FormRequest**: `rules()` のバリデーションを正常系・異常系で検証し、`toForm()` が検証済みの値から正しい Form を生成することを確認する。

```php
class CreatePostRequestTest extends TestCase
{
    /** @test */
    public function 有効な入力は検証を通過する(): void
    {
        $validator = Validator::make(
            ['title' => 'テスト投稿', 'body' => '本文'],
            (new CreatePostRequest())->rules(),
        );

        $this->assertTrue($validator->passes());
    }

    /** @test */
    public function タイトル未指定_検証に失敗する(): void
    {
        $validator = Validator::make(
            ['body' => '本文'],
            (new CreatePostRequest())->rules(),
        );

        $this->assertTrue($validator->fails());
        $this->assertArrayHasKey('title', $validator->errors()->toArray());
    }

    /** @test */
    public function toFormは検証済みの値からFormを生成する(): void
    {
        $request = CreatePostRequest::create('/api/v1/posts', 'POST', [
            'title' => 'テスト投稿',
            'body'  => '本文',
        ]);
        $request->setContainer(app())->validateResolved();

        $form = $request->toForm();

        $this->assertSame('テスト投稿', $form->title);
        $this->assertSame('本文', $form->body);
    }
}
```

**UseCase**: 依存クラス（Service）をすべてMockeryでモックし、UseCaseのオーケストレーションロジックのみを検証する。全 `public` メソッドをテストする。

```php
class RegisterUserUseCaseTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        $this->userService = Mockery::mock(UserService::class);
        $this->useCase = new RegisterUserUseCase(
            $this->userService,
        );
    }

    /** @test */
    public function ユーザー登録が正常に完了する(): void { ... }

    /** @test */
    public function メールドメイン検証が失敗するとユーザーが作成されない(): void { ... }
}
```

**Service**: 依存が少ないため原則モックなしで直接インスタンス化する。全 `public` メソッドの正常系・異常系を網羅する。

```php
class UserServiceTest extends TestCase
{
    protected function setUp(): void
    {
        parent::setUp();
        $this->service = new UserService();
    }

    /** @test */
    public function 許可されたドメインのメールは検証を通過する(): void { ... }

    /** @test */
    public function ブロック対象ドメインのメールは例外が発生する(): void { ... }
}
```

## Feature テスト規約

`RefreshDatabase` トレイトを使用し、実際のDBを使って検証する。モックは原則使わない。
確認項目はステータスコード・レスポンスJSON構造・DB状態の3点を基本とする。
管理者向けテストでは、一般ユーザーが管理者エンドポイントにアクセスした場合の `403` も必ず確認する。

```php
// Feature/Api/User/Post/CreatePostTest.php
class CreatePostTest extends TestCase
{
    use RefreshDatabase;

    /** @test */
    public function 認証済みユーザーが投稿を作成できる(): void
    {
        $response = $this->actingAs($this->user)
                         ->postJson('/api/v1/posts', [...]);

        $response->assertStatus(201)
                 ->assertJsonStructure(['id', 'title', 'body', 'status']);

        $this->assertDatabaseHas('posts', ['title' => 'テスト投稿']);
    }

    /** @test */
    public function 未認証ユーザーは401を返す(): void { ... }

    /** @test */
    public function バリデーションエラーは422を返す(): void { ... }
}

// Feature/Api/Admin/Post/ForceDeletePostTest.php
class ForceDeletePostTest extends TestCase
{
    use RefreshDatabase;

    /** @test */
    public function 管理者が任意の投稿を物理削除できる(): void
    {
        $post = Post::factory()->create();

        $this->actingAs($this->admin)
             ->deleteJson("/api/admin/v1/posts/{$post->id}/force")
             ->assertStatus(204);

        $this->assertDatabaseMissing('posts', ['id' => $post->id]);
    }

    /** @test */
    public function 一般ユーザーは管理者エンドポイントにアクセスできない(): void
    {
        $post = Post::factory()->create();

        $this->actingAs($this->user)
             ->deleteJson("/api/admin/v1/posts/{$post->id}/force")
             ->assertStatus(403);
    }
}
```

## テストメソッド命名規約

日本語で「状況→期待結果」の形式で記述する。
※ Featureテストなど

```php
// 良い例
public function 認証済みユーザーが投稿を作成できる(): void
public function ブロック対象ドメインのメールは例外が発生する(): void
public function 一般ユーザーは管理者エンドポイントにアクセスできない(): void

// 避ける
public function testCreatePost(): void
public function test_success(): void
```

条件の組み合わせが多くパターンが複雑な場合は、アンダーバーで「条件_条件_期待結果」を区切って記述する。
※ Unitテストなど

```php
// 良い例（条件の境界が一目で分かる）
public function 管理者_公開済み投稿_物理削除できる(): void
public function 管理者_下書き投稿_物理削除できる(): void
public function 一般ユーザー_他人の投稿_403を返す(): void
public function 一般ユーザー_自分の投稿_削除できる(): void

// 避ける（区切りがなく条件の境界が読み取りにくい）
public function 管理者が公開済み投稿を物理削除できる場合(): void
public function 一般ユーザーが他人の投稿を削除しようとすると403を返す場合(): void
```
