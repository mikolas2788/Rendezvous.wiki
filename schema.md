## users
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|first_name|string|not null|
|last_name|string|not null|
|location|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## groups
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|creator_id|integer|not null, foreign key|
|location|string|not null, indexed|
|about|text|not null|
|members|string|not null, indexed, unique|
|photos|string|not null|
|discussions|text|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## events
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|creator_id|integer|not null, foreign key|
|group_id|integer|not null, foreign key|
|location|string|not null, indexed|
|attendees|text|not null|
|members|string|not null, indexed, unique|
|photos|string|not null|
|comments|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|
