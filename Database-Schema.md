
**users:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| email_address  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first_name  | string  | not null  |
| last_name  | string  | not null  |

**user_booking:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| booking_id  | integer  | not null, indexed |



**bookings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| check_in  | datetime | not null, indexed  |
| check_out  | datetime  | not null, indexed |
| total_price  | float  | not null  |
| cancel_date  | datetime | not null  |
| num_guest  | integer  | not null |
| timestamps  | datetime  | not null  |

**booking_listing:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| booking_id  | integer  | not null, indexed|
| listing_id  | integer  | not null, indexed |


**user_listing:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| listing_id  | integer  | not null, indexed |


**listings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| name  | string  | not null |
| description  | text  | not null  |
| address  | string  | not null  |
| address2  | string  | not null  |
| max_guest  | integer  | not null |
| lat  | float  |  |
| lng  | float  | |
| activities | text | not null |
| elevation  | float | not null  |
| is_refund  | boolean | not null |

**listing_review:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| review_id  | integer  | not null, indexed |


**user_reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| review_id  | integer  | not null, indexed |


**reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null  |
| date  | datetime  | not null |
| description  | text  | not null|

**listing_photo:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| photo_id  | integer  | not null, indexed |


**user_photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| photo_id  | integer  | not null, indexed |

**photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null |
| uploaded_date  | datetime  | not null|
| description  | text  | not null|

