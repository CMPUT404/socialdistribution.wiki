### Get Posts (GET)

Retrieves a list of posts for the given user UUID

**Endpoint:** /author/{uuid}/posts

**Required Headers:**

* Content-Type: application/json

Response Body (JSON)
```javascript
{
 "posts":[
    { "acl": {"permissions":300, "shared_users":[]},
    "author":{
      "displayname": "username",
      "id":939292394929,
      "host":http://example.org,
      "url":http://example.com/author/1
     },
    "id": 1,
    "text": "post text",
    "date": "2015-03-01",
    "image": null
    "text":"post text",
    "comments":[] },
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
* user, id and date are ready_only and will be accepted but not used.

Request Body (JSON)
```javascript
{
 "text":"post message",
 "acl:{permissions:200, shared_users:[]}
}
```

Response Body (JSON)
```javascript
{
    "acl": {"permissions":300, "shared_users":[]},
    "author":{
      "displayname": "username",
      "id":939292394929,
      "host":http://example.org,
      "url":http://example.com/author/1
     },
    "id": 1,
    "text": "post text",
    "date": "2015-03-01",
    "image": null
    "text":"post text",
    "comments":[]
}
```

HTTP Response Codes: (201, 400, 401)
