# アーキテクチャ

## 概要
Laravelの基本アーキテクチャにDDDの概念を一部取り入れた、レイヤードアーキテクチャを採用する。
1画面/1APIにつき1つのUseCaseクラスを作成し、ビジネスロジックはServiceに集約する。永続化はEloquent Modelが担う。
エンドポイントのコンテキスト（一般ユーザー向け `User` / 管理者向け `Admin`）によって、Controller・FormRequest・Form・UseCaseを分割する。
Service・Modelはコンテキスト非依存の共通資産として扱い、分割しない。

## 更新ルール

このドキュメントは本プロジェクトのアーキテクチャの正本（Single Source of Truth）とする。
**アーキテクチャを変更する場合は、必ず同じ変更内でこの `architecture.md` も更新すること。**

対象となる変更の例:
- レイヤー構成・各層の責務・層間の受け渡し規約の変更
- コンテキスト分割の方針（`User`/`Admin` など）の変更
- ディレクトリ構造・配置先の変更
- 命名規則（UseCase / Service / FormRequest / Form など）の変更
- UseCaseの呼び出し規約の変更

運用:
- 実装とドキュメントを乖離させない。コードだけ変えてこのファイルを更新しないことは認めない。
- 変更が大きい場合は、変更前に本ファイルの該当箇所を先に改訂して方針を合意してから実装する。
- レビュー時（`code-reviewer` / `implementation-plan-reviewer`）も、アーキテクチャに関わる変更で本ファイルが更新されているかを確認観点に含める。

## 構造

```
app/
├── Http/
│   ├── Controllers/
│   │   ├── Api                                # API用エンドポイント
│   │   │   ├── User/                          # 一般ユーザー向けエンドポイント
│   │   │   │   ├── Auth/
│   │   │   │   │   └── AuthController.php
│   │   │   │   └── Post/
│   │   │   │       └── PostController.php
│   │   │   └── Admin/                         # 管理者向けエンドポイント
│   │   └── Web                                # 画面用エンドポイント
│   │   
│   ├── Requests/                              # FormRequest（バリデーション）
│   │   ├── Api/                               # API用FormRequest
│   │   │   ├── User/                          # 一般ユーザー向け
│   │   │   │   ├── Auth/
│   │   │   │   │   └── RegisterRequest.php
│   │   │   │   └── Post/
│   │   │   │       └── CreatePostRequest.php
│   │   │   │
│   │   │   └── Admin/                         # 管理者向け
│   │   └── Web/                               # 画面用FormRequest
│   │
│   └── Forms/                                 # UseCaseへの入力Form（FormRequestから生成・HTTP非依存）
│       ├── Api/                               # API用Form
│       │   ├── User/                          # 一般ユーザー向け
│       │   │   ├── Auth/
│       │   │   │   └── RegisterForm.php
│       │   │   └── Post/
│       │   │       └── CreatePostForm.php
│       │   │
│       │   └── Admin/                         # 管理者向け
│       └── Web/                               # 画面用Form
│
├── UseCase/                                   # UseCase層（1画面/1API = 1ファイル）
│   ├── Api/                                   # API用のUseCase
│   │   ├── User/                              # 一般ユーザー向けUseCase
│   │   │   ├── Auth/
│   │   │   │   └── RegisterUserUseCase.php
│   │   │   └── Post/
│   │   │       ├── CreatePostUseCase.php
│   │   │       └── DeletePostUseCase.php
│   │   └── Admin/                             # 管理者向けUseCase
│   └── Web/                                   # 画面用のUseCase
│
├── Services/                                  # コンテキスト横断の共通ビジネスロジック
│   ├── User/
│   │   └── UserService.php
│   └── Post/
│       └── PostService.php
│
└── Models/                                    # Eloquent Model（DB構造に関する項目のみ記述）
    ├── User.php
    └── Post.php
```

## コンテキスト分割の考え方

| 層 | コンテキスト分割 | 理由 |
|---|---|---|
| Controller | する（User/ Admin/） | エンドポイント・認証方式・レスポンス形式が異なる |
| FormRequest | する（User/ Admin/） | 許可するフィールドや権限チェックが異なる |
| Form | する（User/ Admin/） | FormRequestと対応し、受け取る入力値が異なる |
| UseCase | する（User/ Admin/） | ユースケース自体が異なる（管理者は強制削除など） |
| Service | しない | ビジネスロジックはコンテキスト非依存 |
| Model | しない | Eloquentモデルはコンテキスト非依存 |

## 各層の責務

| 層 | ファイル命名 | 責務 | やってはいけないこと | Eloquentの使用 |
|---|---|---|---|---|
| Controller | `XxxController` | ルーティング・Request受付・Response返却 | ビジネスロジックの記述 | NG |
| FormRequest | `XxxRequest` | バリデーション・Form生成 | DB操作・ビジネスルール | NG |
| Form | `XxxForm` | UseCaseとController間の値の受け渡し（イミュータブル） | バリデーション・ビジネスロジック | NG |
| UseCase | `XxxUseCase` | 1ユースケースの進行・トランザクション管理 | 複数ユースケースにまたがる処理 | OK |
| Service | `XxxService` | ビジネスロジック・ビジネスルール | UIの知識・HTTPの知識 | OK |
| Model | Eloquent Model | リレーション定義・キャスト定義 | ビジネスロジック | NG |

## 命名規則

- **UseCase**: `{動詞}{対象}UseCase`（例: `RegisterUserUseCase`, `CreatePostUseCase`, `DeletePostUseCase`, `ForceDeletePostUseCase`）
- **Service**: `{対象}Service`（例: `UserService`, `PostService`）
- **FormRequest**: `{動詞}{対象}Request`（例: `RegisterRequest`, `CreatePostRequest`）
- **Form**: `{動詞}{対象}Form`（例: `RegisterForm`, `CreatePostForm`）

## UseCaseの呼び出し規約

`__invoke` メソッドに統一し、Controller から `$this->useCase($form)` の形式で呼び出す。

## 層間の受け渡し規約

- **Controller → UseCase**: FormRequest でバリデーションし、`toForm()` で生成した **Form** を UseCase に渡す。FormRequest 自体は UseCase へ渡さない。

Form は FormRequest を基に生成する HTTP 非依存のイミュータブルな入力オブジェクト。これにより UseCase・Service を FormRequest から切り離し、Unit テストでは Form を直接組み立てて UseCase を呼び出せる。

```php
// FormRequest — バリデーション済みの値から Form を生成
class CreatePostRequest extends FormRequest
{
    public function rules(): array { /* ... */ }

    public function toForm(): CreatePostForm
    {
        return new CreatePostForm(
            title: $this->validated('title'),
            body:  $this->validated('body'),
        );
    }
}

// Controller — FormRequest から生成した Form を UseCase に渡す
public function store(CreatePostRequest $request): JsonResponse
{
    $created = ($this->createPostUseCase)($request->toForm());

    return response()->json($created->toArray(), 201);
}

// UseCase — Form を受け取り、トランザクション内で Service を呼び出して Eloquent Model を返す
class CreatePostUseCase
{
    public function __construct(
        private readonly PostService $postService,
    ) {}

    public function __invoke(CreatePostForm $form): Post
    {
        return DB::transaction(
            fn (): Post => $this->postService->create(
                title: $form->title,
                body:  $form->body,
            ),
        );
    }
}
```