## users
| column name | data type | details | 
|:------------|:------------:|:------------:|
-[]|id|integer|not null, primary key|
-[]|username|string|not null, indexed, unique|
-[]|email|string|not null, indexed, unique|
-[]|password_digest|string|not null|
-[]|session_token|string|not null, indexed, unique|
-[]|first_name|string||
-[]|last_name|string||
-[]|profile_picture_url|string||
-[]|bio|text||
-[]|longitude|float|not null|
-[]|latitude|float|not null|
|created_at|datetime|not null|
|updated_at|datetime|not null|

## groups
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|creator_id|integer|not null, indexed, foreign key|
|group_picture_url|string|not null|
|longitude|float|not null|
|latitude|float|not null|
|about|text|not null|
|public|boolean|default true|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `creator_id` references a user

## events
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|title|string|not null, indexed, unique|
|creator_id|integer|not null, indexed, foreign key|
|group_id|integer|not null, indexed, foreign key|
|event_picture_url|string|not null|
|longitude|float|not null|
|latitude|float|not null|
|start_time|date|not null|
|end_time|date|not null|
|details|text|not null|
|price|float||
|public|boolean|default true|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `creator_id` references a user
* `group_id` references a group

## members
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|group_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references a user 
* `group_id` references a group

## attendees
| column name | data type | details | 
|:------------|:------------:|:------------:|
|id|integer|not null, primary key|
|user_id|integer|not null, indexed, foreign key|
|event_id|integer|not null, indexed, foreign key|
|status|boolean|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|
* `user_id` references a user 
* `event_id` references a event