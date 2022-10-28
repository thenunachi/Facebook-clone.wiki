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

## Get post by ownerId
### Request
 * URL:/api/user/:userId/posts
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
* URL: /api/user/:userId/posts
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
* URL: /api/user/:userId/posts/:postId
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
* URL: /api/user/:userId/posts/:postId
* Methods: DELETE

### Response
  * Header:
    * Content-Type: application/json
  * Status Code: 200
  * Body:  {
  "message": "Successfully deleted",
  "statusCode": 200
}

# Comments
## Get all comments for posts 
### Request
* Require Authentication: True
* URL: /api/user/:userId/posts/postId/comments
* Methods: GET
* Body: None
### Response
* Header:
    * Content-Type: application/json
* Status Code: 200
* Body:{Comments:[{postId,longText_comments}]}

## Create a comment
### Request
* Require Authentication: True
* URL: /api/user/:userId/posts/postId/comments
* Methods: POST
* Body: {userId,postId,longText_comments}

### Response
* Header:
    * Content-Type: application/json
* Status Code: 200
* Body:{Comments:[{userId,postId,longText_comments}]}

## Edit comment 
### Request
* Require Authentication: True
* URL: /api/user/:userId/posts/postId/comments/:commentId
* Methods: PUT
* Body: {userId,postId,longText_comments}

### Response
* Header:
    * Content-Type: application/json
* Status Code: 200
* Body:{Comments:[{userId,postId,longText_comments}]}

## Delete a comment
### Request
* Require Authentication: True
* URL /api/user/:userId/posts/postId/comments/:commentId
* Methods: DELETE
* Body: None

## Response
* Header:
  * Content-Type: application/json
* Status Code: 200
* Body:{
  "message": "Successfully deleted",
  "statusCode": 200
}
