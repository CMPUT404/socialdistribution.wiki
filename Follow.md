### Get Followers (GET)

Retrieves a list of followers for the given user UUID

**Endpoint:** /author/followers/{username}

**Required Headers:**

* Content-Type: application/json

Response Body (JSON)
```javascript
{
    followee:"username"
    followers: [
        "follower_username",
        ...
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
