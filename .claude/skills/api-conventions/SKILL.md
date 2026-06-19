---
name: api-conventions
description: このプロジェクトのREST API設計規約
---

# REST API設計規約

このプロジェクトで統一すべきAPI設計ルール。

## URLパス設計
- URL パスはkebab-case を使用
  - ✅ `/api/v1/user-profiles`
  - ✅ `/api/v1/posts/{id}/comments`
  - ❌ `/api/v1/UserProfiles`
  - ❌ `/api/v1/user_profiles`

## JSONレスポンス
- JSONプロパティはcamelCaseを使用
  ```json
  {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "emailAddress": "john@example.com",
    "createdAt": "2024-01-15T10:30:00Z"
  }
  ```

## 一覧エンドポイント
- 必ずページネーション対応（LengthAwarePaginator）
  ```json
  {
    "data": [...],
    "links": { "first": "...", "last": "...", "next": "..." },
    "meta": { "current_page": 1, "per_page": 15, "total": 100 }
  }
  ```

- クエリパラメータ：
  - `?page=1` ページ番号
  - `?per_page=20` 1ページあたりの件数
  - `?sort=name` ソートキー
  - `?order=asc|desc` ソート順序
  - `?search=keyword` 検索キーワード

## エラーレスポンス
統一されたエラーレスポンス形式：
```json
{
  "message": "バリデーションエラーが発生しました",
  "errors": {
    "email": ["メールアドレスは必須です"],
    "password": ["パスワードは8文字以上である必要があります"]
  }
}
```

## HTTPステータスコード
- `200 OK` - 成功（GET, PUT, PATCH）
- `201 Created` - 作成成功（POST）
- `204 No Content` - 削除成功・レスポンスボディなし（DELETE）
- `400 Bad Request` - リクエスト不正
- `401 Unauthorized` - 認証なし
- `403 Forbidden` - 認可なし
- `404 Not Found` - リソース不在
- `422 Unprocessable Entity` - バリデーションエラー
- `500 Internal Server Error` - サーバーエラー

## 認証
- Bearer トークン（Sanctum）を使用
- リクエストヘッダ：
  ```
  Authorization: Bearer {token}
  ```

## リソースクラス設計
`app/Http/Resources/` に配置：
```php
declare(strict_types=1);

class UserResource extends JsonResource
{
    public function toArray(Request $request): array
    {
        return [
            'id' => $this->id,
            'firstName' => $this->first_name,
            'lastName' => $this->last_name,
            'emailAddress' => $this->email,
            'createdAt' => $this->created_at?->toIso8601String(),
        ];
    }
}
```

## ペイロードデザイン
- ネストは最大2層まで（パフォーマンス考慮）
- リレーション情報が必要な場合は別エンドポイント
  ```
  GET /api/v1/users/{id}
  GET /api/v1/users/{id}/posts
  ```

## API バージョニング
- URLパスに版情報を含める：`/api/v1/`
- 破壊的変更の場合は新バージョンを作成
- 古いバージョンはサポート期間を明記

## ドキュメント
- 全エンドポイントをOpenAPI/Swagger で文書化
- 例リクエスト・レスポンスを含める
- エラーケースも記載
