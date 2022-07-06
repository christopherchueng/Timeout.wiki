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
| alarm_list_id | integer | not null, Foreign key |

![Screen Shot 2022-07-06 at 10 58 30 AM](https://user-images.githubusercontent.com/78316838/177593538-43677229-74ed-4841-9976-cca1459acac2.png)



