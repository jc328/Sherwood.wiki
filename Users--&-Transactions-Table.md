> ### users

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
email | string | not null, unique
password | string | not null
session_token | string | not null, unique
created_at | datetime | not null
updated_at | datetime | not null

***
> ### transactioins

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
price | integer | not null
share_quantity | integer | not null
stock_id| integer | foreign_key, not null
user_id | integer | foreign_key, not null
created_at | datetime | not null
updated_at | datetime | not null

* stock_id references stocks(id) table
* user_id references user(id) table
