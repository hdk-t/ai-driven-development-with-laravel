# API一覧

> ⚠️ **これは作成例（サンプル）です。** 実プロジェクトの API ではありません。運用開始時に実システムの内容へ差し替えてください。

システムが提供する API エンドポイントの一覧。URI・HTTP メソッド・コンテキスト・認証・対応 UseCase を記す。

| No | 機能名 | URI | メソッド | ルート名 | コンテキスト | 認証 | 対応 UseCase | 詳細設計書 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | ユーザー登録 | `/api/v1/users` | POST | `users.store` | User | 不要 | `RegisterUserUseCase` | [ユーザー登録機能_詳細設計.md](../ユーザー登録機能_詳細設計.md) |
| 2 | 投稿作成 | `/api/v1/posts` | POST | `posts.store` | User | 必要 | `CreatePostUseCase` | （未作成） |
| 3 | 投稿削除 | `/api/v1/posts/{id}` | DELETE | `posts.destroy` | User | 必要 | `DeletePostUseCase` | （未作成） |
| 4 | 投稿の物理削除 | `/api/admin/v1/posts/{id}/force` | DELETE | `admin.posts.force-destroy` | Admin | 必要（管理者） | `ForceDeletePostUseCase` | （未作成） |

## 凡例

- **対応 UseCase**: 1 API = 1 UseCase（[.claude/rules/architecture.md](../.claude/rules/architecture.md) の規約）。命名は `{動詞}{対象}UseCase`。
- **認証**: 不要 / 必要 / 必要（管理者）。管理者向け API は一般ユーザーアクセス時に 403 を返す（詳細設計・Feature テストで必ず確認する）。
- リクエスト/レスポンスの詳細（パラメータ・バリデーション・異常系ステータス）は各機能の詳細設計書「API設計書」を参照する。
