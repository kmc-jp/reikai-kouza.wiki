```mysql
CREATE TABLE members (
  id VARCHAR(30) PRIMARY KEY,
  registration_date DATE NOT NULL,
  preferred_day_of_week TINYINT UNSIGNED NOT NULL,
  is_active BOOLEAN NOT NULL,
);
```

```mysql
CREATE TABLE history (
  assignment_id INT UNSIGNED AUTO_INCREMENT,
  member_id VARCHAR(30) NOT NULL,
  assignment_date DATE NOT NULL,
  quota_by_bot BOOLEAN NOT NULL,
  title VARCHAR(200) NOT NULL,
  material_url VARCHAR(200) NOT NULL,
  PRIMARY KEY(assignment_id),
  FOREIGN KEY (member_id)
    REFERENCES members(id)
    ON DELETE RESTRICT ON UPDATE RESTRICT,
  FOREIGN KEY (assignment_date)
    REFERENCES meetings(date)
    ON DELETE RESTRICT ON UPDATE RESTRICT,
) AUTO_INCREMENT = 1000000;
```

```mysql
CREATE TABLE meetings (
  date DATE PRIMARY KEY,
  will_be_held BOOLEAN NOT NULL,
)
```

<!--
例会講座が行われない日を管理するテーブルを追加

### テーブルの構造

| 日付 |
| ---- |
| 20220407 |

```
create table reikai_kouza_holidays (holidays int);
```

-->

