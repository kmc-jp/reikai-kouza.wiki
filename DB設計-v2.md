```mysql
create table reikai_kouza (
  id varchar(30),
  registration_date int,
  preferred_day_of_week tinyint,
  assigned_date int,
  assignment_group int,
  announced_date int,
  announcement_status tinyint,
  message_ts varchar(20)
);
```