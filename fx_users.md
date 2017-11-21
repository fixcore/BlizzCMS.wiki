## fx_users

>Here all countries are stored. In the registry you can choose the country of origin and take this table.


| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No |
| name | varchar (100) | | No |
| surname | varchar (100) | | No |
| username | varchar (100) | | No |
| email | varchar (100) | | No |
| question | int (10) | | No |
| answer | varchar (100) | | No |
| year | int (10) | | No |
| month | int (10) | | No |
| day | int (10) | | No |
| date | int (10) | | No |
| profile | varchar (100) | | No | default.jpg |

**id**
* ID of the account, is in [account](https://trinitycore.atlassian.net/wiki/spaces/tc/pages/2130004/account#account-id).

**name**
* First name - It will be taken from the registry.

**surname**
* Last name - It will be taken from the registry.

**username**
* Username - It will be taken from the registry.

**email**
* Email - It will be taken from the registry.

**question**
* Question - It will be taken from the registry.
> They are extracted from [fx_questions](https://github.com/fixcore/BlizzCMS/wiki/fx_questions)

**answer**
* Secret answer - It will be taken from the registry.

**year**
* Year of birth - It will be taken from the registry.

**month**
* Month of birth - It will be taken from the registry.

**day**
* Day of birth - It will be taken from the registry.

**date**
* Registration date - It will be taken from the registry.
> Timestamp must be used

**profile**
* Name of the image file
> It is obtained from assets/images/profiles