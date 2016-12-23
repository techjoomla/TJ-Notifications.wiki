## Table : tj_notification_providers
List of all providers. When a new provider is added a new row is inserted into this table

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| provider | varchar (100) | | Eg : email / sms / push / local / easysocial / jomsocial |
| state | INT (1) | | 1 = Enabled / 0 = Disabled |

**Keys**
- provider (Primary)


## Table : tj_notification_templates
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

**Keys**
- id (Primary)
- client-key-provider (Composite, Unique)

## Table : tj_notification_user_exclusions
This table stories only rows for notifications that the user has chosen to disable. Everything else is assumed to be enabled. 

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| provider | VARCHAR (100) | | FK to tj_notification_providers |

**Keys**
- Note that this table does not have any auto-increment primary key
- user_id
- client-key-provider (Composite only, not unique)

## Table : tj_notification_queue

| Column name | Type | Default | Comment |
| ----------  | ---- | ------- | ------  |
| id | int (11) | | |
| user_id | int (11) | | |
| client | varchar  (100) | | FK to tj_notification_templates.client |
| key | varchar (100) | | FK to tj_notification_templates.key |
| provider | varchar (100) | | |
| parsed_body | INT(1) | | |
| expiry | DATETIME | 0000-00-00 00:00:00 | Only notifications having a future expiry date or a 0000-00-00 expiry date will be processed |
| sent | INT(1) | 0 | Sent is marked when the adaptor returns true for the send() method |
| read | INT(1) | 0 | |
| sent_date | DATETIME | | |
| read_date | DATETIME | | |

**Keys**
- client-key-provider (Composite only, not unique)
- user_id