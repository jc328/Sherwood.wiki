> ### users

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
email | string | not null, unique
password | string | not null
session_token | string | not null, unique
created_at | datetime | not null
updated_at | datetime | not null


