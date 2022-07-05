### `Users`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| hashedPassword | string | not null |


### `Alarm list`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null, unique |
| userId | integer | not null, fk |


### `Alarm`

| column name | data type | details |
| ------- | --- | --- |
| id | integer | not null, primary key |
| name | string | not null |
| hour | int | not null |
| minutes | string | not null |
| meridiem | string | not null |
| sound | string |
| repeat | string |
| snooze | boolean |

### `Alarm list alarms`

| column name | data type | details |
| ------- | --- | --- |
| alarm_list_id | integer | not null, fk |
| alarm_id | integer | not null, fk |

![Screen Shot 2022-07-05 at 4 27 44 PM](https://user-images.githubusercontent.com/78316838/177419437-958e21a4-5748-4e68-84a5-151981224b1a.png)

