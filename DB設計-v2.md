```mysql
CREATE DATABASE reikai_kouza;
USE reikai_kouza;
```

## members
部員の情報を管理

```mysql
CREATE TABLE members (
  id VARCHAR(30) PRIMARY KEY,
  registration_date DATE NOT NULL,
  preferred_day_of_week TINYINT UNSIGNED NOT NULL,
  is_active BOOLEAN NOT NULL
);
```

| Slack User ID | 登録日 | 希望曜日 | アクティブかどうか |
| ---- | ---- | ---- | ---- |
| "U01U7S3UFAB" | 20211107 | 1 | 1 |

## meetings
例会の開催情報を管理

```mysql
CREATE TABLE meetings (
  date DATE PRIMARY KEY,
  will_be_held BOOLEAN NOT NULL
);
```

| 日付 | 開催されるかどうか |
| ---- | ---- |
| 20220526 | 1 |
| 20220530 | 1 |
| 20220602 | 0 |

## assignments
指名情報を管理

```mysql
CREATE TABLE assignments (
  member_id VARCHAR(30) PRIMARY KEY,
  has_assigned BOOLEAN NOT NULL,
  last_assigned_date DATE NOT NULL,
  FOREIGN KEY (member_id)
    REFERENCES members(id)
    ON DELETE RESTRICT ON UPDATE RESTRICT
);
```

| Slack User ID | 指名済みかどうか | 最終指名日 | 返答待ちかどうか | 指名メッセージタイムスタンプ |
| ---- | ---- | ---- | ---- | ---- |
| "U01U7S3UFAB" | 0 | 20220330| 0 | 1640084405.000900 |

## history
講座履歴を管理

```mysql
CREATE TABLE history (
  assignment_id INT UNSIGNED AUTO_INCREMENT,
  member_id VARCHAR(30) NOT NULL,
  assignment_date DATE NOT NULL,
  is_waiting_response BOOLEAN NOT NULL,
  has_canceled BOOLEAN NOT NULL,
  title VARCHAR(400) NOT NULL,
  material_url VARCHAR(600) NOT NULL,
  PRIMARY KEY(assignment_id),
  FOREIGN KEY (member_id)
    REFERENCES members(id)
    ON DELETE RESTRICT ON UPDATE RESTRICT,
  FOREIGN KEY (assignment_date)
    REFERENCES meetings(date)
    ON DELETE RESTRICT ON UPDATE RESTRICT
) AUTO_INCREMENT = 1000000;
```

| 講座ID | Slack User ID | 担当日 | キャンセルされたかどうか | 講座タイトル | スライドURL |
| ---- | ---- | ---- | ---- | ---- | ---- |
| 1000012 | "U01U7S3UFAB" | 20220526 | 0 | "44Gt44GT44KS6KOF44GG44Gf44KB44Gr5b+F6KaB44GqMTDjga7jgrPjg4g=" | "aHR0cHM6Ly9leGFtcGxlLmNvbS9pX2FtX2NhdC8ucGRm" |

## tokens
APIトークンの管理

```mysql
CREATE TABLE tokens (
  token VARCHAR(128) PRIMARY KEY,
  is_management_permission_required BOOLEAN NOT NULL
);
```

| トークン (SHA256ハッシュ) | 権限レベルがAdminかどうか |
| ---- | ---- |
| "1e6acf8c3767f50f0bebc794fc9da6d815214ca88c96a1cfcdc769a6afe605a8de5951b717bfe61789f46dc0043ab834a3f3d626e460f05f9351ff7cc64f838e" | 1 |

## nonces
nonceの管理

```mysql
CREATE TABLE nonces (
  nonce VARCHAR(64) PRIMARY KEY,
  opaque VARCHAR(32) UNIQUE NOT NULL,
  id VARCHAR(30) NOT NULL,
  is_admin_level BOOLEAN NOT NULL,
  nonce_count TINYINT NOT NULL,
  valid_until DATETIME NOT NULL,
  FOREIGN KEY (id)
    REFERENCES members(id)
    ON DELETE RESTRICT ON UPDATE RESTRICT
);
```

| nonce | opaque | Slack User ID | 権限レベルがAdminかどうか | カウント | 有効期限 |
| ---- | ---- | ---- | ---- | ---- | ---- |
| "e7012c608c1f75fe5234513fdbdd8527f6ad7e66aee4ed1a826342fa52eadbd8" | "6117832c0dc0960f24d16381f43ea4d4" | "U01U7S3UFAB" | 1 | 3 | 2022-05-29 15:00:30 |

## owners
講座管理者を管理

```mysql
CREATE TABLE owners (
  id VARCHAR(30) PRIMARY KEY,
  FOREIGN KEY (id)
    REFERENCES members(id)
    ON DELETE RESTRICT ON UPDATE RESTRICT
);
```

| ID |
| ---- |
| "U01U7S3UFAB" |

