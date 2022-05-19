V2アップデートに向けた設計
Authorization Headerにトークンを入れてリクエストする。無効なトークンの場合は401を返す。その他の一般エラーに対しては400を返す。`reason`フィールドにエラーの詳細が入っているが、エラーメッセージは変更される場合がありあくまで補助的なものである。また、400番台エラー時の`reason`フィールドの存在は保証しない。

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
SlackユーザーIDを指定して、確定している担当日の状態を取得する。

### レスポンス例

#### 200
```js
{
  ok: true,
  id: "U123456789",
  ts: 1652835159,
  assignment: {
    assigned: true,
    date: 20220519,
    quota_by_bot: true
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `PUT /api/v2/assignment/`
SlackユーザーID・希望日・元の担当日 (botによる割り当ての場合のみ) ・枠種別を指定して、講座に登録する。

### パラメーター例
```js
{
  date: 20220526,
  id: "U123456789",
  original_assigned: 20220519,
  quota_by_bot: true
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  id: "U123456789",
  ts: 1652835159,
  assignment: {
    date: 20220526,
    quota_by_bot: true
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `PUT /api/v2/assignment.cancel/`
ユーザーIDと日付を指定して、講座の担当をキャンセルする

### パラメーター例
```js
{
  date: 20220526,
  id: "U123456789",
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  id: "U123456789",
  ts: 1652835159,
  canceled_assignment: {
    date: 20220526,
    quota_by_bot: false
  }
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Assignment Not Found"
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `GET /api/v2/assignment.info/`
直近の担当者情報を取得する (部員に公開されている範囲の情報のみ)

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      id: "U123456789",
      date: 20220519,
      quota_by_bot: true
    },
    {
      id: "U234567890",
      date: 20220526,
      quota_by_bot: false
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: ""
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `GET /api/v2/meetings.info/`
2ヶ月先までの例会の開催日を取得する

### レスポンス例

#### 200
```js
{
  ok: true,
  meetings: [
    {
      date: 20220519,
      held: true
    },
    {
      date: 20220523,
      held: false
    },
    {
      date: 20220626,
      held: true
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: ""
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `GET /api/v2/management/assignment.info/`
担当者情報を取得する (確定済みのもの全て)

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      id: "U123456789",
      date: 20220519,
      quota_by_bot: true
    },
    {
      id: "U234567890",
      date: 20220526,
      quota_by_bot: false
    },
    {
      id: "U123456789",
      date: 20220606,
      quota_by_bot: false
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: ""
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `GET /api/v2/management/members.info/`
ユーザー情報の一覧を取得する

`id`を除き、レスポンスに含ませたいフィルードは`,`で結合して記述する

### パラメーター例
```js
{
  id: "U123456789,U234567890",
  filter: "preferred_day_of_week, assigned_date"        // idは常に含まれるので、指定しなくても良い
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  members: [
    {
      id: U123456789,
      preferred_day_of_week: "Monday",
      assigned_date: 20220519
    },
    {
      id: U234567890,
      preferred_day_of_week: "Both",
      assigned_date: 20220526
    }
  ],
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Field Not Found"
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

#### 404
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Not found"
}
```

## `PUT /api/v2/management/members.update/`
メンバーの追加・削除を行う

## `PUT /api/v2/management/meetings.update/`
例会の開催情報を更新する
