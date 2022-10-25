# User
## Get current user 
   *   URL:/api/session

# Posts
## Get all posts
### Request
   *  URL: /api/posts
   * Methods: GET
### Response
  * Header:
  * Content-Type: application/json
  * Status Code: 200
  * Body: {"Posts":[
{ longText
}
]}

## Get product by ownerId
### Request
 * URL:/api/posts/:ownerId 
 * Methods: GET
### Response
  * Header:
  * Content-Type: application/json
  * Status Code: 200
  * Body: {"Posts":[
{ longText
}
]}

## Create a post
### Request
* URL: /api/posts
* Methods: POST
* Header:
    * Content-Type: application/json
* Body: {longText}
### Response
  * Header:
  * Content-Type: application/json
  * Status Code: 200
  * Body:  {longText}

## Edit a post
### Request
* URL: /api/posts
* Methods: PUT
* Header:
    * Content-Type: application/json
* Body: {longText}
### Response
  * Header:
  * Content-Type: application/json
  * Status Code: 200
  * Body:  {longText}

## Delete a post
### Request
* URL: /api/posts/:id
* Methods: DELETE

### Response
  * Header:
    * Content-Type: application/json
  * Status Code: 200
  * Body:  {
  "message": "Successfully deleted",
  "statusCode": 200
}
