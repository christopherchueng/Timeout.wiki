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
| userId | integer | not null, Foreign key |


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
| userId | integer | not null, Foreign key |

### `Alarm list alarms`

| column name | data type | details |
| ------- | --- | --- |
| alarm_list_id | integer | not null, Foreign key |
| alarm_id | integer | not null, Foreign key |

![Screen Shot 2022-07-06 at 9 26 30 AM](https://user-images.githubusercontent.com/78316838/177573952-5fceb304-d034-4558-bce0-863d92efa08a.png)


