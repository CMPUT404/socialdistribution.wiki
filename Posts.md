### Get Posts (GET)

Retrieves a list of posts for the given user UUID

**Endpoint:** /author/{uuid}/posts

**Required Headers:**

* Content-Type: application/json

Response Body (JSON)
```javascript
{
 "posts":[
    {"user":
     {"username": "username",
      "first_name": "firstname",
      "last_name": "lastname"
     },
    "id": 1,
    "text": "post text",
    "date": "2015-03-01",
    "image": null}
 ]
}
```

HTTP Response Codes: (200, 400, 401)

### Create Post (POST)

Create a post for the currently authenticated user.

**Endpoint:** /author/post

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

**Fields:**

* The text field is mandatory.
* public and fof are optional and default to false
* user, id and date are ready_only and will be accepted but not used.

Request Body (JSON)
```javascript
{
 "text":"post message",
 "public":true,
 "fof":false
}
```

Response Body (JSON)
```javascript
{
"user":{"username":"bsmith","first_name":"bill","last_name":"smith"},
"id":2,
"text":"Hello World",
"public":false,
"fof":false,
"date":"2015-03-07",
"image":null
}
```

HTTP Response Codes: (201, 400, 401)
