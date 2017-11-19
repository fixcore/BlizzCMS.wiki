## fx_events

>Here the custom server events are stored.

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| title | varchar (100) | | No |
| description | text | | No |
| date_event_start | int (10) | | No |
| date_event_end | int (10) | | No |
| date| int (10) | | No |

**title**
* Name of the event

**description**
* Description of the event

**date_event_start**
* Start date of the event, _**you must use timestamp**_

**date_event_end**
* Final date of the event, _**you must use timestamp**_

**date**
* Publication date _**you must use timestamp**_