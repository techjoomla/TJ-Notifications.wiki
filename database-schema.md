## Database Schema
The notifications uses the following tables.

**#__tj_notification_templates**

| Column Name | Data Type | Description |
|:-----------------|:-------------|:---------------|
| id | INT | NOT NULL  AUTO_INCREMENT PRIMARY KEY |
| client | VARCHAR | NOT NULL |
| key | VARCHAR | NOT NULL |
| email_status | INT| NOT NULL |
| sms_status | INT | NOT NULL |
| push_status |  INT |  NOT NULL|
| web_status | INT | NOT NULL |
| email_body | TEXT | NOT NULL |
| sms_body | TEXT | NOT NULL |
| push_body | TEXT | NOT NULL |
| web_body | TEXT | NOT NULL |
| email_subject | TEXT | NOT NULL |
| sms_subject | TEXT | NOT NULL |
| push_subject | TEXT | NOT NULL |
| web_subject | TEXT | NOT NULL |
| state | INT | NOT NULL |
|created_on  | DATE | NOT NULL |
| updated_on | DATE | NOT NULL |
| is_override | INT | NOT NULL |

**#__tj_notification_providers**

| Column Name | Data Type | Description |
|---------------|-------------|--------------|
| provider | VARCHAR | NOT NULL  PRIMARY KEY |
| state | INT | NOT NULL |

**#__tj_notification_user_exclusions**

| Column Name | Data Type | Description |
|---------------|-----------|---------------|
| user_id | INT | NOT NULL |
| client | VARCHAR | NOT NULL |
| key | VARCHAR | NOT NULL |
| provider | VARCHAR | NOT NULL |
