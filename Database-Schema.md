
**users:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| email_address  | string  | not null, indexed, unique  |
| password_digest  | string  | not null  |
| session_token  | string  | not null, indexed, unique  |
| first_name  | string  | not null  |
| last_name  | string  | not null  |

* index on `email_address, unique: true`
* index on `session_token, unique: true`


**user_booking:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| booking_id  | integer  | not null, indexed |

* index on `user_id, booking_id`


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

* index on `check_in, check_out`

**booking_listing:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| booking_id  | integer  | not null, indexed|
| listing_id  | integer  | not null, indexed |

* index on `booking_id, listing_id`

**user_listing:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| listing_id  | integer  | not null, indexed |

* index on `user_id, listing_id`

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

* index on `listing_id, review_id`

**user_reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| review_id  | integer  | not null, indexed |

* index on `user_id, review_id`

**reviews:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| date  | datetime  | not null |
| description  | text  | not null|

**listing_photo:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| photo_id  | integer  | not null, indexed |

* index on `listing_id, photo_id`

**user_photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| user_id  | integer  | not null, indexed|
| photo_id  | integer  | not null, indexed |

* index on `user_id, photo_id`

**photos:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| uploaded_date  | datetime  | not null|
| description  | text  | not null|

