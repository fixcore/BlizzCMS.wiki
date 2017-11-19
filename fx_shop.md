## fx_shop

>Here everything that will be sold in the store is saved.

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| title | varchar (100) | | No |
| description | text | | No |
| image | varchar (100) | | No | | assets/images/shop
| price_donate | int (11) |
| price_vote | int (11) |
| type | int (11) | | No | | 1-item or 2-query
| type_id | int (11) | | | | only if type = 1
| type_query | varchar (100) | | | | only if type = 2

**title**
* Product name

**description**
* Product description

**image**
* Name of the image file next to its extension. **_External URLs are not accepted._**
> The image must be saved in assets/images/shop

**price_donate**
* Value of the product with the donation currency

**price_vote**
* Value of the product with the voting currency

**type**
* 1 = If the product is an item
* 2 = If the product is a SQL query

**type_id**
* Here you will put the id of the item, it must exist in your world -> item_template
> Remember that to use this method you must type 1

**type_query**
* Here you should use the query with SQL syntax. Some shortcuts:
> Get account id: { fx_sess_id }
1. Query example: "UPDATE account SET name = 'newname' WHERE id = $id";