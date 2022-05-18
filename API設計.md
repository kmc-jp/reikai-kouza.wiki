V2アップデートに向けた設計
Authorization Headerにトークンを入れてリクエストする。無効なトークンの場合は401を返す。その他の一般エラーに対しては400を返す。`reason`フィールドに詳細がある。
クライアント側がデータを受け取った場合は、リクエスト署名を検証してから使う。検証の手順は後述する。

## 概要

### `/api`
内部API用エンドポイント

### `/check`
死活管理用エンドポイント

### `/events`
イベントサブスクリプション用エンドポイント

### `/interactivity`
ユーザー操作用エンドポイント

### `/slash`
スラッシュコマンド用エンドポイント

## `/api` エンドポイント設計

### `GET /api/assignment/:id`

#### 200
```js
{
  ok: true,
  ts: 1652835159
  assignment: {
    date: 20220518
  }
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: "id not found"
}
```

#### 401
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Unauthorized"
}
```
