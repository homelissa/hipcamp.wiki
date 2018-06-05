
**users:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| email_address  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first_name  | string  | not null  |
| last_name  | string  | not null  |




**bookings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key|
| listing_id  | integer  | not null, indexed, foreign key  |
| check_in  | datetime | not null  |
| check_out  | datetime  | not null |
| price_per_day  | float  | not null  |
| is_refund  | boolean | not null |
| cancel_date  | date | not null  |
| timestamps  | datetime  | not null  |

**listings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed, foreign key|
| name  | string  | not null |
| description  | text  | not null  |
| address  | string  | not null  |
| num_guest  | integer  | not null |
| activities | text | not null |
| elevation  | float | not null  |


**reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| date  | date  | not null |
| user_id  | integer  | not null  |
| description  | text  | not null|

**photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null |
| property_id  | integer  | not null  |
| uploaded_date  | date  | not null|
| description  | text  | not null|

