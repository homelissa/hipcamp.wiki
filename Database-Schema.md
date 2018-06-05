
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
| check_in  | datetime | not null, indexed  |
| check_out  | datetime  | not null, indexed |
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
| lat  | float  |  |
| lng  | float  | |
| activities | text | not null |
| elevation  | float | not null  |

**listing_review:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| review_id  | integer  | not null, indexed |


**reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null  |
| date  | date  | not null |
| description  | text  | not null|

**listing_photo:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| photo_id  | integer  | not null, indexed |

**photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null |
| uploaded_date  | date  | not null|
| description  | text  | not null|

