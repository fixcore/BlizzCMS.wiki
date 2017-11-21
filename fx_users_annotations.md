## fx_users_annotations

>Here the account entries are saved

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| iduser | int (10) |
| annotation | text | | No |
| date | int (10) | | No |

**iduser**
* ID of the person who comments. It is taken from [fx_users](https://github.com/fixcore/BlizzCMS/wiki/fx_users)

**annotation**
* Annotation

**date**
* Date of the annotation. **_Timestamp must be used_**