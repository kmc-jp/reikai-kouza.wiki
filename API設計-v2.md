V2アップデートに向けた設計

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

# API一覧

- [`POST /api/auth/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apiauth)
- [`GET /api/assignment/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apiassignment)
- [`POST /api/assignment.register/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apiassignmentregister)
- [`POST /api/assignment.update/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apiassignmentupdate)
- [`POST /api/assignment.cancel/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apiassignmentcancel)
- [`GET /api/assignments.info/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apiassignmentsinfo)
- [`GET /api/assignments.history/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apiassignmentshistory)
- [`GET /api/member.info/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apimemberinfo)
- [`POST /api/member.update/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apimemberupdate)
- [`GET /api/meetings.info/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apimeetingsinfo)
- [`GET /api/management/all_assignments.info/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apimanagementall_assignmentsinfo)
- [`GET /api/management/all_assignments.history/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apimanagementall_assignmentshistory)
- [`GET /api/management/members.info/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#get-apimanagementmembersinfo)
- [`POST /api/management/members.update/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apimanagementmembersupdate)
- [`POST /api/management/meetings.update/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apimanagementmeetingsupdate)

## エラー
以下に示す認証の手続きにおいて、認証が拒否された場合は401、不正なエンドポイントの指定が行われた場合は404、その他の場合は400で返却する。`reason` フィールドにはエラーの詳細が記載されている場合があるが、エラーメッセージの形式は変更される場合がある。また、400番台エラー時の `reason` フィールドの存在は保証しない。

# 認証・リクエスト署名の検証
ここでは、このAPIを使用するにあたっての認証およびリクエスト署名の検証手続きと、使用上の注意点を示す。

以下のトークンを使用する。
- [APIトークン](https://github.com/kmc-jp/reikai-kouza/wiki/%E6%96%87%E5%AD%97%E6%95%B0%E5%88%B6%E9%99%90-v2#api%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3--%E5%85%B1%E6%9C%89%E7%BD%B2%E5%90%8D%E3%82%B7%E3%83%BC%E3%82%AF%E3%83%AC%E3%83%83%E3%83%88%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3)
- [共有署名シークレットトークン](https://github.com/kmc-jp/reikai-kouza/wiki/%E6%96%87%E5%AD%97%E6%95%B0%E5%88%B6%E9%99%90-v2#api%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3--%E5%85%B1%E6%9C%89%E7%BD%B2%E5%90%8D%E3%82%B7%E3%83%BC%E3%82%AF%E3%83%AC%E3%83%83%E3%83%88%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3)

保存場所と保存方法は以下の通りとする。
- APIトークン：SHA256ハッシュを [`tokens` テーブル](https://github.com/kmc-jp/reikai-kouza/wiki/DB%E8%A8%AD%E8%A8%88-v2#tokens) に保存
- 共有署名シークレットトークン：外部ファイルに保存

## 権限レベル
| 権限レベル | 概要 | 通常権限 | 管理者権限 |
| -------- | -------- | -------- | -------- |
| ![Normal](https://img.shields.io/badge/Level-Normal-blueviolet) |  通常権限で実行可能であり、特定のIDに紐付かないもの | 🟢 実行可能 | 🟢 実行可能 |
| ![Normal+](https://img.shields.io/badge/Level-Normal+-blue) | 通常権限で実行可能であり、特定のIDに紐付くもの | 🟡 実行可能、ただし自分のID以外への操作を指定した場合は401エラー | 🟢 全員のIDに対する操作を実行可能 |
| ![Admin](https://img.shields.io/badge/Level-Admin-red) | 管理者権限で実行 | 🔴 実行不可 | 🟢 全員のIDに対する操作を実行可能 |

`/api/management/` APIは `Admin`、それ以外のAPIは `Normal` および `Normal+` の権限レベルが設定されている。権限レベルは下に行くほど強くなる。

## APIトークンの権限レベル

それぞれのAPIトークンには、通常権限または管理者権限が付与されている。通常権限のトークンを指定した場合は、Slack User IDに対して認証されるため、自分のID以外への操作を指定することはできない。管理者権限のトークンを指定した場合は、全員のIDに対する操作を実行可能。

## 管理者
例会講座の管理をする部員 (基本的には会長と副会長) 、およびアプリ自身が登録されている。アプリ自身を管理者として登録しているのは、特定の部員を永遠に管理者にしないための措置である。

## 認証の手続き
Digest access authentication (RFC 7616) を利用した認証を行う。以下の手順を正しく踏むことでリクエストが認証される。

1. `/api/auth/` にIDを指定して `POST` リクエストを行う。401で返却された場合は、指定されたIDに対して新規のnonceが発行されている。

通常権限での認証を行う場合、IDはSlack User IDを指定する。管理者として認証する場合は、`"ADMIN"` と Slack User ID を `:` で結合した文字列を IDとして指定する。(例: `ADMIN:U123456789`)

`WWW-Authenticate` ヘッダの値は以下のようになっている。

```
WWW-Authenticate: Digest
    realm="reikai-kouza@ryokohbato.me",
    qop="auth",
    algorithm=SHA-256,
    nonce="e7012c608c1f75fe5234513fdbdd8527f6ad7e66aee4ed1a826342fa52eadbd8",
    opaque="6117832c0dc0960f24d16381f43ea4d4"
```

2. `nonce`, `username`, `nc`, `cnonce`, `response`, `opaque`, `uri` を正しく指定することで任意のAPIを叩くことができる。ただし、nonceの期限は30秒なので注意。

- `nonce`
- `username` : nonceに対応するID
- `nc` : 当該のnonceを使用して行われたリクエストの総数。(常に16進数8桁) ただし、`/api/auth/` に対するリクエストはリクエスト総数に含めない。
- `cnonce` : クライアント側で生成される乱数
- `response` : 以下に示す手順で生成される文字列
- `opaque` : 同じ値を返す
- `uri` : リクエストするエンドポイント

`response` の生成手順: `SHA256(SHA256(username:realm:API_TOKEN):nonce:nc:cnonce:qop:SHA256((method:uri)))`

以下は、`/api/assignment/` にリクエストする場合の `Authorization` ヘッダの値の例である。

```
Authorization: Digest
    realm="reikai-kouza@ryokohbato.me",
    qop=auth,
    algorithm=SHA-256,
    uri="/api/assignment/",
    username="U123456789",
    nonce="e7012c608c1f75fe5234513fdbdd8527f6ad7e66aee4ed1a826342fa52eadbd8",
    nc=00000001,
    cnonce="022fc1d9d331f7386913c0c75eb9fc3ac9a8dfe9a232c7ce9f0b94fa6e530676",
    response="01ba4719c80b6fe911b091a7c05124b64eeece964e09c058ef8f9805daca546b",
    opaque="6117832c0dc0960f24d16381f43ea4d4"
```

`nonce`, `username`, `nc`, `cnonce`, `opaque`, `uri` のうちいずれかが不正だった場合 (`nonce` が期限切れになっていた場合を含む) は401エラーとなる。この場合も `nc` は更新される

`response` の値が計算結果と一致すれば通常権限または管理者権限で認証され、`nc` が更新される。

## レスポンスの検証
以下に示す通り、`タイムスタンプの確認` および `リクエスト署名の検証` を必ず行うこと

### タイムスタンプの確認
`X-Reikai-Kouza-Request-Timestamp` HTTP ヘッダの値を確認し、30秒以上前の時刻を表すタイムスタンプだった場合はレスポンスを破棄する。

例えば、現時刻が `2022/6/1 18:00:00 GMT+0900 (JST)` であった場合、`X-Reikai-Kouza-Request-Timestamp` HTTP ヘッダの値が `1654073970000` よりも小さい値であった場合は、レスポンスを破棄する。

```js
const d = new Date(2022,5,1,18,0);           // 2022/6/1 18:00:00
console.log(d.getTime() - 30 * 1000);        // 1654073970000
```

### リクエスト署名の検証
APIからのレスポンスは、リクエスト署名を検証してから使用する。検証の手順は以下の通り。

APIバージョンを示す文字列を `V`、`X-Reikai-Kouza-Request-Timestamp` HTTP ヘッダの値を `T` とする。ただし、`V` は現時点では常に文字列 `v2` である。

続いて、得られたレスポンスから空白を含めないJSON文字列を作成し、これを `R` とする。

```js
JSON.stringify({
  ok: true,
  assignment: {
    assignment_id: 1000012,
    date: 20220526,
    quota_by_bot: true,
    title: "ねこ入門",
    material_url: ""
  },
  id: "U123456789",
  ts: 1652835159
});

// '{"ok":true,"assignment":{"assignment_id":1000012,"date":20220526,"quota_by_bot":true,"title":"ねこ入門","material_url":""},"id":"U123456789","ts":1652835159}'
```

`V`、`T`、`R` の3つの文字列を、全て `:` で結合し、文字列 `V:T:R` を得ます。この文字列に対して、共有署名シークレットトークンをキーとしたSHA256ハッシュを計算する。この値と `X-Reikai-Kouza-Signature` HTTP ヘッダの値とを比較し、一致しない場合はレスポンスを破棄する。

```js
const crypto = require("crypto");

const SECRET_TOKEN = "SECRET_TOKEN";
const V = "v2";
const T = 1654074000000;
const R = '{"ok":true,"assignment":{"assignment_id":1000012,"date":20220526,"quota_by_bot":true,"title":"ねこ入門","material_url":""},"id":"U123456789","ts":1652835159}';

const baseString = `${V}:${T}:${R}`;

const hash = crypto.createHmac("sha256", SECRET_TOKEN).update(baseString).digest("hex");

console.log(`Base String: ${baseString}`);
// Base String: v2:1654074000000:{"ok":true,"assignment":{"assignment_id":1000012,"date":20220526,"quota_by_bot":true,"title":"ねこ入門","material_url":""},"id":"U123456789","ts":1652835159}

console.log(`Hash: ${hash}`);
// Hash: f79bbf6f4f88dc47f974df220e12e17d390c80e585392cc0637f4b5477eed909
```

# API概要
ここでは、全てのAPIの概要およびパラメーターとレスポンスの例を示す。

全てのAPIに対する共通の事項として、ヘッダ形式、401エラーになる場合および日付の形式について述べておく。

## ヘッダ形式

### `/api/auth/` の場合
`WWW-Authenticate` ヘッダは上記の通り
```
WWW-Authenticate: Digest
    realm="reikai-kouza@ryokohbato.me",
    qop="auth",
    algorithm=SHA-256,
    nonce="7ypf/xlj9XXwfDPEoM4URrv/xwf94BcCAzFZH4GiTo0v",
    opaque="FQhe/qaU925kfnzjCev0ciny7QMkPqMAFRtzCUYo5tdS"
```
の形式

### `/api/auth/` 以外の場合
nonceは生成されないため、`WWW-Authenticate` ヘッダはない。

## 401エラーになる場合

401エラーになるのは、以下の場合

- `nonce`, `username`, `nc`, `cnonce`, `opaque` のうちいずれかが不正だった場合 (`nonce` が期限切れになっていた場合を含む)
- 上記の認証手順において、`response` の計算結果が一致しなかった場合
- `Normal+` の権限レベルが設定されているAPIで、認証されていないID (自分のものとは異なるID) に対する操作が指定された場合
- `Admin` の権限レベルが設定されているAPIで、通常権限での実行が行われた場合
- 管理者に登録されていない部員が管理者権限のトークンを指定した場合

## 日付の形式
以下、全ての日付はこの形式で表され、この形式に従わない日付表現は全て不正とする。

日付は8桁の正の整数で表される。上位4桁は年、続く2桁は月、下位2桁は日を表す。桁が不足する場合は0で埋め、必ず桁が不足することのないようにする。

`00010203`は西暦1年2月3日、`20220527`は西暦2022年5月27日を表す。

- 年は0001~9999
- 月は01~12
- 日は
  - 01~28 (閏年ではなく、月が2のとき)
  - 01~29 (閏年で、月が2のとき)
  - 01~30 (月が4,6,9,11のとき)
  - 01~31 (月が1,3,5,7,8,10,12のとき)

ただし、西暦`N`年が閏年であることを、以下の条件のうちいずれかを満たすものとして定義する。
- `N % 400 == 0`
- `N % 4 == 0` かつ `N % 100 != 0`

----------------

## `POST /api/auth/`
新規のnonceを発行する。401が返された場合は、新規のnonceが発行されている。

通常権限での認証を行う場合、IDはSlack User IDを指定する。管理者として認証する場合は、`"ADMIN"` と Slack User ID を `:` で結合した文字列を IDとして指定する。(例: `ADMIN:U123456789`)

詳細は `認証の手続き` を参照。

### パラメーター例
```js
{
  id: "U123456789"
}
```

```js
{
  id: "ADMIN:U234567890"
}
```

### レスポンス例

#### 401
```js
{
  ok: false,
  ts: 1652835159,
  reason: "Unauthorized"
}
```

#### 400
```js
{
  ok: false,
  reason: "ID Not Found",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
一部は本来401を返却するべきだが、このAPIのみ例外的に全てのエラーで400を返却する。

- IDの指定が不正であった場合 (非アクティブな旧部員のIDが指定された場合も不正となる)
- 管理者に登録されていない部員が管理者権限で認証を行おうとした場合
- パラメーターの指定に過不足があった場合

## `GET /api/assignment/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

SlackユーザーIDを指定して、確定している担当日の状態を取得する。含まれる講座の情報は当日のものまでで、それ以前のものは含まれない。また、日付のみを考慮し、時刻は無関係である。日付は日本標準時を基準とするものとする。

### パラメーター例
```js
{
  id: "U123456789"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      assignment_id: 1000012,
      date: 20220519,
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: "https://example.com"
    },
    {
      assignment_id: 1000019,
      date: 20220613,
      quota_by_bot: false,
      title: "ねこ入門 - 改",
      material_url: ""
    }
  ],
  id: "U123456789",
  ts: 1652835159
}
```

```js
{
  ok: true,
  assignments: [],
  id: "U234567890",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "ID Not Found",
  ts: 1652835159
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
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- パラメーターの指定に過不足があった場合

## `POST /api/assignment.register/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

SlackユーザーID・担当日・枠種別・講座タイトルを指定して、講座に登録する。

### パラメーター例
```js
{
  date: 20220526,
  id: "U123456789",
  quota_by_bot: true,
  title: "ねこ入門"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  assignment: {
    assignment_id: 1000012,
    date: 20220526,
    quota_by_bot: true,
    title: "ねこ入門",
    material_url: ""
  },
  id: "U123456789",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "Invalid Date",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- 日付の形式が不正であった場合
- 指定された日程が月曜日でも木曜日でもなかった場合
- 指定された日付に例会が開催されない場合
- 既に同じ日に同一の部員の講座が登録されていた場合 (1人が同じ日に2つの講座を登録することはできない)
- 既に同じ日に2つ以上の講座が登録されていた場合 (同じ日に3つ以上の講座は開催されない)
- タイトルが長すぎる場合
- パラメーターの指定に過不足があった場合

## `POST /api/assignment.update/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

確定済みの講座の延期・および講座タイトル・スライドURLの更新を行う。

### パラメーター例
```js
{
  assignment_id: 1000015,
  date: 20220530,
  title: "ねこ入門 - 改",
  material_url: "https://example.com"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  assignment: {
    assignment_id: 1000015,
    date: 20220530,
    quota_by_bot: true,
    title: "ねこ入門",
    material_url: "https://example.com"
  },
  all_assignments: [
    {
      assignment_id: 1000015,
      date: 20220530,
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: "https://example.com"
    },
    {
      assignment_id: 1000019,
      date: 20220613,
      quota_by_bot: false,
      title: "ねこ入門 - 改",
      material_url: ""
    }
  ],
  id: "U123456789",
  ts: 1652835159
}
```

```js
{
  ok: true,
  assignment: {
    date: 20220526,
    original_title: "ねこ入門",
    quota_by_bot: true,
    title: "ねこ入門 - 改"
  },
  id: "U123456789",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "Title Too Long",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- 日付の形式が不正であった場合
- 指定された日程が月曜日でも木曜日でもなかった場合
- 指定された日付に例会が開催されない場合
- 既に同じ日に同一の部員の講座が登録されていた場合 (1人が同じ日に2つの講座を登録することはできない)
- 既に同じ日に2つ以上の講座が登録されていた場合 (同じ日に3つ以上の講座は開催されない)
- タイトルが長すぎる場合
- 資料リンクがリンクとしての形式を満たしていない場合
- 資料リンクが長すぎる場合
- パラメーターの指定に過不足があった場合

## `POST /api/assignment.cancel/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

ユーザーIDと日付を指定して、講座の担当をキャンセルする

### パラメーター例
```js
{
  assignment_id: 1000015
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  canceled_assignment: {
    assignment_id: 1000015,
    date: 20220530,
    quota_by_bot: true,
    title: "ねこ入門",
    material_url: "https://example.com"
  },
  all_assignments: [
    {
      assignment_id: 1000019,
      date: 20220613,
      quota_by_bot: false,
      title: "ねこ入門 - 改",
      material_url: ""
    }
  ],
  id: "U123456789",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "Assignment Not Found",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- パラメーターの指定に過不足があった場合

## `GET /api/assignments.info/`
![Normal](https://img.shields.io/badge/Level-Normal-blueviolet)

直近の担当者情報を取得する (部員に公開されている範囲の情報のみ)

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      id: "U123456789",
      assignment_id: 1000012,
      date: 20220519,
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: "https://example.com"
    },
    {
      id: "U234567890",
      assignment_id: 1000015,
      date: 20220530,
      quota_by_bot: false,
      title: "ねこのふりをする方法",
      material_url: ""
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
なし

## `GET /api/assignments.history/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

過去に担当した例会講座の一覧を取得する

### パラメーター例
```js
{
  id: "U123456789"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      assignment_id: 1000012,
      date: 20220519,
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: ""
    },
    {
      assignment_id: 1000033,
      date: 20220707,
      quota_by_bot: false,
      title: "ねこ入門 -  改",
      material_url: "https://example.com"
    }
  ],
  id: "U123456789",
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "ID Not Found",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- パラメーターの指定に過不足があった場合

## `GET /api/member.info/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

登録されたユーザー情報を取得する

### パラメーター例
```js
{
  id: "U123456789"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  info: {
      is_active: false,
      preferred_day_of_week: "Both",
      registration_date: 20211111,
  },
  id: "U123456789",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "ID Not Found",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- パラメーターの指定に過不足があった場合

## `POST /api/member.update/`
![Normal+](https://img.shields.io/badge/Level-Normal+-blue)

登録されたユーザー情報を更新する。active状態は変更できない。[`POST /api/management/meetings.update/`](https://github.com/kmc-jp/reikai-kouza/wiki/API%E8%A8%AD%E8%A8%88-v2#post-apimanagementmeetingsupdate) を使用する。

### パラメーター例
```js
{
  id: "U123456789",
  preferred_day_of_week: "Monday"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  info: {
      is_active: false,
      preferred_day_of_week: "Monday",
      registration_date: 20211111,
  },
  id: "U123456789",
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "ID Not Found",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- パラメーターの指定に過不足があった場合
- `preferred_day_of_week` が `Monday`, `Thursday`, `Both` のいずれでもなかった場合

## `GET /api/meetings.info/`
![Normal](https://img.shields.io/badge/Level-Normal-blueviolet)

2ヶ月先までの例会の開催日を取得する

### レスポンス例

#### 200
```js
{
  ok: true,
  meetings: [
    {
      date: 20220519,
      will_be_held: true
    },
    {
      date: 20220523,
      will_be_held: true
    },
    {
      date: 20220526,
      will_be_held: true
    },

    // 中略

    {
      date: 20220711,
      will_be_held: true
    },
    {
      date: 20220714,
      will_be_held: false
    },
    {
      date: 20220718,
      will_be_held: false
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
なし

## `GET /api/management/all_assignments.info/`
![Admin](https://img.shields.io/badge/Level-Admin-red)

担当者情報を取得する (確定済みのもの全て)

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      id: "U123456789",
      assignment_id: 1000012,
      date: 20220519,
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: "https://example.com"
    },
    {
      id: "U234567890",
      assignment_id: 1000015,
      date: 20220530,
      quota_by_bot: false,
      title: "",
      material_url: "https://example.com"
    },
    {
      id: "U123456789",
      assignment_id: 1000023,
      date: 20220606,
      quota_by_bot: false,
      title: "ねこのふりをする方法",
      material_url: ""
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
なし

## `GET /api/management/all_assignments.history/`
![Admin](https://img.shields.io/badge/Level-Admin-red)

過去の全ての例会講座の一覧を取得する

### レスポンス例

#### 200
```js
{
  ok: true,
  assignments: [
    {
      assignment_id: 1000012,
      date: 20220519,
      id: "U123456789",
      quota_by_bot: true,
      title: "ねこ入門",
      material_url: ""
    },
    {
      assignment_id: 1000013,
      date: 20220519,
      id: "U234567890",
      quota_by_bot: false,
      title: "京都ねこスポット10選",
      material_url: "https://example.com"
    },
    {
      assignment_id: 1000015,
      date: 20220526,
      id: "U345678901",
      quota_by_bot: false,
      title: "未定",
      material_url: ""
    },
    {
      assignment_id: 1000016,
      date: 20220530,
      id: "U123456789",
      quota_by_bot: false,
      title: "ねこ入門 -  改",
      material_url: "https://example.com"
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
なし

## `GET /api/management/members.info/`
![Admin](https://img.shields.io/badge/Level-Admin-red)

ユーザー情報の一覧を取得する

複数のIDを指定する場合は`,`で結合し、全員を対象にする場合は`*`を指定する。

### パラメーター例
```js
{
  id: "U123456789,U234567890"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  members: [
    {
      id: "U123456789",
      is_active: true,
      preferred_day_of_week: "Monday",
      registration_date: 20211107,
    },
    {
      id: "U234567890",
      is_active: false,
      preferred_day_of_week: "Both",
      registration_date: 20211111,
    }
  ],
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "Field Not Found",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- IDの指定が不正であった場合 (ただし、非アクティブな旧部員のIDも指定できる。`^((U[0-9A-Z]+,)*U[0-9A-Z]+|\*)$`の正規表現に一致しない場合は不正な指定として扱う。また、いずれかのIDが登録されていなかった場合も不正として扱う。)
- パラメーターの指定に過不足があった場合

## `POST /api/management/members.update/`
![Admin](https://img.shields.io/badge/Level-Admin-red)

メンバーの追加・削除を行う。1回のリクエストでは、追加と削除の一方のみ可能。複数のIDを列挙する場合は、`,`で結合して記述する

### パラメーター例
```js
{
  action: "add",
  id: "U123456789,U234567890"
}
```

```js
{
  action: "delete",
  id: "U123456789"
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  result: {
    action: "add",
    id: [
      "U123456789",
      "U234567890"
    ]
  },
  members: [
    {
      id: "U123456789",
      is_active: true,
      preferred_day_of_week: "Both",
      registration_date: 20220524,
    },
    {
      id: "U234567890",
      is_active: true,
      preferred_day_of_week: "Both",
      registration_date: 20220524,
    },
    {
      id: "U345678901",
      is_active: false,
      preferred_day_of_week: "Monday",
      registration_date: 20211111,
    }
  ],
  ts: 1652835159
}
```

#### 400
```js
{
  ok: false,
  reason: "Action Invalid",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- Actionが `add`, `delete` のいずれでもない場合
- IDの指定が不正であった場合 (`^(U[0-9A-Z]+,)*U[0-9A-Z]+$`の正規表現に一致しない場合は不正な指定として扱う。`delete`の場合はいずれかのIDがアクティブな部員として登録されていなかった場合も不正として扱う。)
- パラメーターの指定に過不足があった場合

## `POST /api/management/meetings.update/`
![Admin](https://img.shields.io/badge/Level-Admin-red)

例会の開催情報を更新する。4ヶ月先の情報まで変更できる。

### パラメーター例
```js
{
  date: 20220718,
  will_be_held: false
}
```

### レスポンス例

#### 200
```js
{
  ok: true,
  updated_meeting: {
    date: 20220718,
    will_be_held: false
  },
  meetings: [
    {
      date: 20220519,
      will_be_held: true
    },
    {
      date: 20220523,
      will_be_held: true
    },
    {
      date: 20220526,
      will_be_held: true
    },

    // 中略

    {
      date: 20220711,
      will_be_held: true
    },
    {
      date: 20220714,
      will_be_held: false
    },
    {
      date: 20220718,
      will_be_held: false
    },

    // 中略

    {
      date: 20220912,
      will_be_held: true
    },
    {
      date: 20220915,
      will_be_held: true
    },
    {
      date: 20220919,
      will_be_held: true
    }
  ],
  ts: 1652835159,
}
```

#### 400
```js
{
  ok: false,
  reason: "Meeting Date Invalid",
  ts: 1652835159
}
```

#### 401
```js
{
  ok: false,
  reason: "Unauthorized",
  ts: 1652835159
}
```

#### 404
```js
{
  ok: false,
  reason: "Not found",
  ts: 1652835159
}
```

### エラーとなる場合 (400)
- 日付の形式が不正であった場合
- 指定された日程が月曜日でも木曜日でもなかった場合
- パラメーターの指定に過不足があった場合
