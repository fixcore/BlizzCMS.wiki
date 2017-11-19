## fx_news_comments

>Here you will take the best items from the store

>The system will take maximum 10 products and is ordered from highest to lowest by ID

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| id_new | int (10) |
| commentary | text | | No |
| date | int (10) | | No |
| author | int (10) | | No |

**id_new**
* ID of the news, it is taken from [fx_news](https://github.com/fixcore/BlizzCMS/wiki/fx_news)

**commentary**
* Comment for the news

**date**
* Date of the comment. **_Timestamp must be used_**

**author**
* ID of the person who comments. It is taken from [fx_users](https://github.com/fixcore/BlizzCMS/wiki/fx_users)