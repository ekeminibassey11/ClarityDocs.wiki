## Overview
JSONPlaceholder is a free fake API for testing and prototyping. This page covers HTTP requests like GET, POST, PUT for the /posts resource.

_Note: This is a fake API, and no data is actually persisted._

## Authentication
None required.

**Base URL:** https://jsonplaceholder.typicode.com

---

## Get a Post

### Endpoint
GET /posts/{id}

### Path Parameters

Name | Type | Required | Meaning
--- | --- | --- | --- |
Id | Integer | Yes | Unique identifier of the post to retrieve. |

### Sample Request

`https://jsonplaceholder.typicode.com/posts/1`

### Sample Response
 `{
    "userId": 1,
    "id": 2,
    "title": "qui est esse",
    "body": "est rerum tempore vitae\nsequi sint nihil reprehenderit dolor beatae ea dolores neque\nfugiat blanditiis voluptate porro vel nihil molestiae ut reiciendis\nqui aperiam non debitis possimus qui neque nisi nulla"
}`

### Response Fields
Name | Type | Meaning
--- | --- | --- | 
UserId | Integer | ID of the user who wrote the post |
Id | Integer | Unique identifier of the post |
Title | String | Title of the post |
Body | String | The post's content |
---

## Create a Post

### Endpoint
POST /posts

### Parameters

Name | Type | Required | Meaning
--- | --- | --- | --- |
UserId | Integer | Yes | The ID of the author of the post |
Title | String | Yes | Title of the post |
Body | String | Yes | The post's content |

### Sample Request

**cURL**

​```bash
curl -X POST https://jsonplaceholder.typicode.com/posts \
  -H "Content-Type: application/json" \
  -d '{
    "userId": 1,
    "title": "My first test post",
    "body": "This is a test post created for documentation purposes."
  }'
​```

**Request Body**

​```json
{
  "userId": 1,
  "title": "My first test post",
  "body": "This is a test post created for documentation purposes."
}
​```

### Sample Response

**201 Created**
​```json
{
  "userId": 1,
  "title": "My first test post",
  "body": "This is a test post created for documentation purposes.",
  "id": 101
}
​```

### Response Fields

Name | Type | Meaning
--- | --- | --- | 
Id | Integer | Unique identifier of the post that has been created |
UserId | Integer | The ID of the author of the post |
Title | String | Title of the post |
Body | String | The post's content |
---

## Update a Post (PUT)

### Endpoint
PUT /posts/{id}

### Path Parameters
Name | Type | Required | Meaning
--- | --- | --- | --- |
Id | Integer | Yes | Unique identifier of the post to be updated |

### Body Parameters
Name | Type | Required | Meaning
--- | --- | --- | --- | 
Id | Integer | Yes | Unique identifier of the post to be updated |
UserId | Integer | Yes | The ID of the author of the post |
Title | String | Yes | Post's updated title |
Body | String | Yes | Post's updated content |

### Sample Request

`curl --request PUT \
  --url https://jsonplaceholder.typicode.com/posts/2 \
  --header 'Content-Type: application/json' \
  --data '{
    "id": 2,
    "userId": 1,
    "title": "Updated test post",
    "body": "This post has been updated using PUT."
  }'`
### Sample Response
**200 OK**
`{
  "id": 2,
  "userId": 1,
  "title": "Updated test post",
  "body": "This post has been updated using PUT."
}`

### Response Fields
Name | Type | Meaning
--- | --- | --- | 
Id | Integer | Unique identifier of the post that has been updated |
UserId | Integer | The ID of the author of the updated post |
Title | String | Title of the updated post |
Body | String | The post's updated content |
---

*This is a self-directed documentation sample created for portfolio purposes, based on the public JSONPlaceholder API.*