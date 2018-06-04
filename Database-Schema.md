Database Schema


**users:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| email_address  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first_name  | varchar(255)  | not null  |
| last_name  | varchar(255)  | not null  |




**bookings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| Content Cell  | Content Cell  | Content Cell  |
| Content Cell  | Content Cell  | Content Cell  |

