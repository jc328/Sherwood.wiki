![Database Model](https://u.cubeupload.com/aaronkyle/625ScreenShot20200710at.png)

> ### users

column name | data type | details
------| ----------| -------
id | integer | primary key, not null
email | string | not null, unique
password | string | not null
account_balance | integer | not null
session_token | string | not null, unique
created_at | datetime | not null
updated_at | datetime | not null

***
> ### transactions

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


***

> ###  Watch List

| Column Name                | Data Type | Details                                   |
|----------------------------|-----------|-------------------------------------------|
| Id                         | Integer   | Primary Key, Not Null                     |
| List Name                  | String    | Unique, Not Null, References User Table   |
| Stock                      | String    | Unique, Not Null, References Stocks Table |
| Symbol                     | String    | Unique, Not Null                          |
| Current Price              | Integer   | Not Null                                  |
| Growth/Decline Since Added | Integer   | Not Null                                  |
| Created At                 | Datetime  | Not Null                                  |
| Updated At                 | Datetime  | Not Null                                  |

***

> ###  stocks

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| Id          | Integer   | Primary Key, Not Null |
| Stock       | String    | Unique, Not Null      |
| Symbol      | String    | Unique, Not Null      |
| Created At  | Datetime  | Not Null              |
| Updated At  | Datetime  | Not Null              |



