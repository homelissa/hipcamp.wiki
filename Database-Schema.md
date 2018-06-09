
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
* `unique: true` on `booking_id`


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


**listings:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| host_id  | integer  | not null, indexed, foreign key  |
| name  | string  | not null |
| description  | text  | not null  |
| address  | string  | not null  |
| daily_cost  | float  | not null  |
| max_guest  | integer  | not null |
| lat  | float  | not null |
| lng  | float  | not null|
| is_camping  | boolean  | not null  |
| allow_pets | boolean  | not null |
| is_wifi  | boolean  | not null  |
| is_toilets | boolean  | not null |
| is_showers  | boolean  | not null  |
| is_biking | boolean  | not null |
| is_fishing | boolean  | not null |
| is_paddling | boolean  | not null |
| is_horseback_riding | boolean  | not null |
| is_surfing | boolean  | not null |
| is_climbing | boolean  | not null |
| elevation  | float | not null  |
| check_in_after  | string | not null |
| check_out_before  | string | not null |
| icon_url  | string | not null |

* `host_id` references users 

**listing_review:**

| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  | not null, primary key  |
| listing_id  | integer  | not null, indexed|
| review_id  | integer  | not null, indexed |

* index on `listing_id, review_id`
* `unique: true` on `listing_id`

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

