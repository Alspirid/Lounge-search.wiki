### users

| column name | data type | details
| --- | --- |--- |
| id | integer | not null, primary key |
| username | string | not null, indexed, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| d_birth | datetime | not null |
| is_host | boolean | not null |
| location_id | integer | not null, foreign key |
| about_text| text | |
| image_url | string | |
| email | string | not null, indexed, unique | 
| created_at | datetime | not null |
| updated_at | datetime | not null |
* location_id references 'location table'


### locations
| column name | data type | details
| --- | --- |--- |
| id | integer | not null, primary key |
| street | string | not null, indexed|
| area | string | not null, indexed|
| image_url | string | not null |
| created_at | datetime | not null |
| updated_at | datetime | not null |


