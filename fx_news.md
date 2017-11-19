## fx_events

>Here the news is hosted.

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| title | varchar (100) | | No |
| image | varchar (100) | | No | new.jpg | assets/images/news |
| description| text | | No |
| date| int (10) | | No |

**title**
* Name of the news

**image**
* Name of the image file together with its extension. **_Unable to add external urls_**

**description**
* Description of the news
> The images must be lodged in this route assets/images/news

**date**
* Publication date _**you must use timestamp**_