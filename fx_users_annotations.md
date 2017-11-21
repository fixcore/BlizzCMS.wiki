## fx_users_annotations

>Here the account entries are saved

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| iduser | int (10) |
| annotation | text | | No |
| date | int (10) | | No |

**iduser**
* ID of the person. It is taken from [account](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130004/account#account-id)

**annotation**
* Annotation

**date**
* Date of the annotation. **_Timestamp must be used_**