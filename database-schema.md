**Table : tj_notification_providers**
This table contains a list of all types of templates across all _clients_. 

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| provider_id | varchar (100) | | Primary Key |
| state | INT (1) | | 1 = Enabled / 0 = Disabled |


**Table : tj_notification_templates**
This table contains a list of all types of templates across all _clients_. 

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| id | int (11) | | Primary Key |
| client | varchar  (100) | | The client (extension) that is defining the notifications |
| key | varchar (100) | | The unique key for the notification. This is unique within a client, but multiple clients may have notifications with the same key  |
| provider | varchar(100) | | FK to tj_notification_providers |
| body | text | | |
| state | int (11) | | |
| created_on | datetime | | |
| updated_on | datetime | | |


Table : tj_notification_preferences

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| provider | VARCHAR (100) | | FK to tj_notification_providers |
| state | INT (1) | | 1 = Enabled / 0 = Disabled |

Table : tj_notification_queue

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| id | int (11) | | |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| provider | varchar (100) | | |
| parsed_body | INT(1) | | |
| email_read | INT(1) | | |
| sms_parsed | INT(1) | | |
| sms_read | INT(1) | | |
| push_parsed | INT(1) | | |
| push_read | INT(1) | | |
| site_parsed | INT(1) | | |
| site_read | INT(1) | | |