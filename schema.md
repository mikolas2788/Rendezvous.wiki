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
|profile_picture_url|string||
|bio|text||
|location|string|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## groups
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|creator_id|integer|not null, indexed, foreign key|
|group_picture_url|string|not null|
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
|creator_id|integer|not null, indexed, foreign key|
|group_id|integer|not null, indexed, foreign key|
|event_picture_url|string|not null|
|location|string|not null, indexed|
|start_time|date|not null|
|end_time|date|not null|
|details|text|not null|
|members|string|not null, indexed, unique|
|photos|string|not null|
|price|float||
|comments|string||
|created_at|datetime|not null|
|updated_at|datetime|not null|

## members
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|group_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## members
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|group_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## attendees
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|event_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|