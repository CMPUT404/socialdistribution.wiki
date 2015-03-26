### Get Timeline (GET)

Retrieves a list of posts/comments of the author, friends and FOAF, for the authenticated author.

**Endpoint:** /author/posts

**Required Headers:**

* Authorization: Token {token}

Response Body (JSON)
```javascript
{
 "posts":[
    "author":{
        "displayname": "username",
        "id": "939292394929",
        "host": "http://example.org",
        "url": "http://example.com/author/1"
    },
    "visibility": "PUBLIC",
    "id": "1a7dsah88d7asndsa",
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