### Get Timeline (GET)

Retrieves a list of posts/comments of the author, friends and FOAF, for the authenticated author.

**Endpoint:** /author/posts

**Required Headers:**

* Authorization: Token {token}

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