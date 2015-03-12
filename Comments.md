### Add Comments to a Post (POST)  

Adds a comment to a users post.  

**Endpoint:** /author/posts/{postid}/comments

**Required Headers:**

* Authentication: Token token  
* Content-Type: application/json

**Fields:**  

* The text field is mandatory.  

Request Body (JSON)  
```javascript
{
    "text":"comment text",
    "acl": {"permissions":300, "shared_users":[]},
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
    "text":"post text",
}
```

### Delete a Comment (DELETE)

Delete a comment by id.

**Endpoint:** /author/posts/comments/{commentid}

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

Response Body (JSON)
```javascript
{
}
```

HTTP Response Codes: (204, 400, 401)  

### Get Comments to a Post (GET)  

Get a comment to a users post.  

**Endpoint:** /author/posts/{postid}/comments

**Required Headers:**

* Authentication: Token token  
* Content-Type: application/json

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
    "text":"post text",
}
```
