## fx_slides

>Here you will take the best items from the store

>The system will take maximum 10 products and is ordered from highest to lowest by ID

| Column Name | Type | Key | Null | Default | Comment
| ------ | ------ | ------ | ------ | ------ | ------ |
| id | int (10) | Yes | No | | Autoincrementable |
| title | varchar (100) |
| image | varchar (100) | | No | image.jpg | assets/images/slides
| mobile_image | varchar (100) | | No | imagemobile.jpg | assets/images/slides

**title**
* Product Id
> Title of the Slide, it will appear.

**image**
* Name of the file along with its extension. **_External URLs are not accepted._**
> The image must be hosted in: **_assets/images/slides_**


**mobile_image**
* Image for small devices. Name of the file along with its extension. **_External URLs are not accepted._**
> The image must be hosted in: **_assets/images/slides_**