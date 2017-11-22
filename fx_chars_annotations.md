## fx_chars_annotations

>Here the account entries are saved

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| idchar | int (10) |
| annotation | text | | No |
| date | int (10) | | No |

**iduser**
* Character Guid. It is taken from [characters](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2129969/characters+table#characters(table)-guid)

**annotation**
* Annotation

**date**
* Date of the annotation. **_Timestamp must be used_**