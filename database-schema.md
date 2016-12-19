
Table : tj_notification_templates

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| id | int (11) | | Primary Key |
| client | varchar  (100) | | The client (extension) that is defining the notifications |
| key | varchar (100) | | The unique key for the notification. This is unique within a client, but multiple clients may have notifications with the same key  |
| email_body | text | | |
| sms_body | text | | |
| push_body | text | | |
| site_body | text | | |
| state | text | | |
| created_on | datetime | | |
| updated_on | datetime | | |


Table : tj_notification_preferences

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| email | INT(1) | | |
| sms | INT(1) | | |
| push | INT(1) | | |
| site | INT(1) | | |

Table : tj_notifications

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| id | int (11) | | |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| email_parsed | INT(1) | | |
| email_read | INT(1) | | |
| sms_parsed | INT(1) | | |
| sms_read | INT(1) | | |
| push_parsed | INT(1) | | |
| push_read | INT(1) | | |
| site_parsed | INT(1) | | |
| site_read | INT(1) | | |