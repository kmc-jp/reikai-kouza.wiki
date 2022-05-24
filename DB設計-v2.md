```mysql
CREATE TABLE members (
  member_id VARCHAR(30) PRIMARY KEY,
  registration_date DATE NOT NULL,
  preferred_day_of_week TINYINT NOT NULL
);
```

```mysql
CREATE TABLE history (
  assignment_id INT UNSIGNED AUTO_INCREMENT,
  member_id VARCHAR(30) NOT NULL,
  assignment_date DATE NOT NULL,
  title VARCHAR(200) NOT NULL,
  url VARCHAR(200) NOT NULL,
  PRIMARY KEY(assignment_id)
) AUTO_INCREMENT = 10000;
```