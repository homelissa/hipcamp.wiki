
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
| check_in  | date | not null  |
| check_out  | date  | not null |
| property_id  | integer  | not null  |
| user_id  | integer  | not null|
| price_per_day  | decimal  | not null  |
| price_per_stay  | decimal  | not null  |
| is_refund  | boolean | not null |
| cancel_date  | date | not null  |
| refund_type  | ?  | not null |
| timestamps  | datetime  | not null  |

**property:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer | not null  |
| name  | string  | not null |
| description  | string  | not null  |
| user_id  | integer  | not null|
| address  | string  | not null  |
| status  | string  | not null  |
| activities | text | not null |
| elevation  | float | not null  |
| current_temperature  | float  | not null |
| review_id  | integer  | not null  |
| photo_id  | integer  | not null  |

**reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer | not null  |
| date  | date  | not null |
| user_id  | integer  | not null  |
| description  | text  | not null|

**photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer | not null  |
| user_id  | integer  | not null |
| property_id  | integer  | not null  |
| uploaded_date  | date  | not null|
| description  | string  | not null|

