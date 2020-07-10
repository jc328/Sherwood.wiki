## Watch List

| Column Name                | Data Type | Details                                   |
|----------------------------|-----------|-------------------------------------------|
| Id                         | Integer   | Primary Key, Not Null                     |
| List Name                  | String    | Unique, Not Null, References User Table   |
| Stock                      | String    | Unique, Not Null, References Stocks Table |
| Symbol                     | String    | Unique, Not Null                          |
| Current Price              | Integer   | Not Null                                  |
| Growth/Decline Since Added | Integer   | Not Null                                  |
| Market Cap                 | Integer   | Not Null                                  |
| Created At                 | Datetime  | Not Null                                  |
| Updated At                 | Datetime  | Not Null                                  |

## Stocks

| Column Name   | Data Type | Details               |
|---------------|-----------|-----------------------|
| Id            | Integer   | Primary Key, Not Null |
| Stock         | String    | Unique, Not Null      |
| Symbol        | String    | Unique, Not Null      |
| Current Price | Integer   | Not Null              |
| Created At    | Datetime  | Not Null              |
| Updated At    | Datetime  | Not Null              |

