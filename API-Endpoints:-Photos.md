## List all photos
To list all photos send a `GET` request to `api/photos`. 

The response will be a JSON array of objects with a key called photo. The value of this will be an object that contains the standard attributes defined for a photo:

| Name | Type | Description |
|------|------|-------------|
| id | number | The photo unique id. |
| author_id | number | The author unique id. |
| author | string | Author name. |
| name | string | The photo's name. |
| image | string | The photo's URL. |
| created_at | string | The created at timestamp. |
| updated_at | string | The updated at timestamp. |
| likes_no | number | The no of likes. |

## Retrieve an existing photo
To retrieve a specific photo details send a `GET` request to `api/photos/:id

The response will be a JSON object with a key called photo. The value of this will be an object that contains the standard attributes defined for a photo (see [List all photos] (https://github.com/Robertmw/imagistral/wiki/_new#list-all-photos))

## Create a new photo
To create a new photo, send a POST request to /api/photos. Set the attributes for the photo you are adding:

| Name | Type | Description | Required | Default |
|------|------|-------------|----------|---------|
| author_id | number | The author unique id. | true | n/a |
| author | string | Author name. | true | n/a |
| name | string | The photo's name. | true | n/a |
| image | string | The photo's URL. | true | n/a |
| likes_no | number | The no of likes. | false | 0 |

## Update a photo
To update an existing photo, send a PUT request to /api/photos/:id. Any attribute valid for the photo can be set to a new value:

| Name | Type | Description | Required |
|------|------|-------------|----------|
| name | string | The photo's name. | true |
| likes_no | number | The no of likes. | true |

The response will be a JSON object with a key called `photo`. The value of this will be a lesson object which contains the standard lesson attributes (see [List all photos] (https://github.com/Robertmw/imagistral/wiki/_new#list-all-photos))

## Delete a photo
To delete a specific photo details send a `DELETE` request to `api/photos/:id`.

The photo will be deleted and the response status will be a 204. This indicates a successful request with no body returned.