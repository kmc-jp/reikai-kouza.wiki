V2アップデートに向けた設計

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

## `/api`エンドポイント設計

### `GET /api/assignment/:id`

#### 200
```js
{
  ok: true,
  assignment: {
    date: 20220518
  }
}
```

#### 400
```js
{
  ok: false,
  reason: "id not found"
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized"
}
```
