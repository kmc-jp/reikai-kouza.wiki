V2アップデートに向けた設計
Authorization Headerにトークンを入れてリクエストする。無効なトークンの場合は401を返す。その他の一般エラーに対しては400を返す。`reason`フィールドにエラーの詳細が入っているが、エラーメッセージは変更される場合がありあくまで補助的なものである。また、エラー時の`reason`フィールドの存在を保証するものではない。

クライアント側がデータを受け取った場合は、リクエスト署名を検証してから使う。検証の手順は後述する。

# 概要

- `/api`
内部API用エンドポイント

- `/check`
死活管理用エンドポイント

- `/events`
イベントサブスクリプション用エンドポイント

- `/interactivity`
ユーザー操作用エンドポイント

- `/slash`
スラッシュコマンド用エンドポイント

# `/api` エンドポイント設計
`/api/v2` エンドポイントにリクエストする

## `GET /api/v2/assignment/:id`
SlackユーザーIDを指定して、確定している担当日情報を取得する。

### レスポンス例

#### 200
```js
{
  ok: true,
  ts: 1652835159,
  assignment: {
    assigned: true
    date: 20220519,
  }
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: "ID Not Found"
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

## `PUT /api/v2/assignment/`
SlackユーザーID・希望日・元の担当日・枠種別を指定して、講座に登録する。

### パラメーター例
```js
{
  date: 20220526,
  id: U123456789,
  original_assigned: 20220519,
  type: "assigned"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  ts: 1652835159,
  assignment: {
    date: 20220526,
    type: "assigned"
  }
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Invalid Date"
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

<!--
## `GET /api/status/:id`
SlackユーザーIDを指定して、担当情報の確定状態を取得する。

#### 200
```js
{
  ok: true,
  ts: 1652835159
  status: {
    date: 20220620
    pending: true,
    response: "postpone",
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
-->