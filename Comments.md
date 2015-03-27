### Add Comments to a Post (POST)  

Adds a comment to a users post.  

**Endpoint:** /post/{postid}/comments

**Required Headers:**

* Authentication: Token token  
* Content-Type: application/json

**Fields:**  

* The comment field is mandatory.  

Request Body (JSON)  
```javascript
{
    "comment":"comment text"
}
```
Response Body (JSON)
```javascript
{
    "author":{
      "displayname": "username",
      "id":939292394929,
      "host":http://example.org,
      "url":http://example.com/author/1
     },
    "guid": "af4ffeg3ghfty61",
    "comment": "post text",
    "pubDate": "2015-03-01",
}
```

### Delete a Comment (DELETE)

Delete a comment by id.

**Endpoint:** /post/{postid}/comments/{commentid}

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

Response Body (JSON)
```javascript
{}
```

HTTP Response Codes: (204, 400, 401)
