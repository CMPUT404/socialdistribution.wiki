### Add Comments to a Post (POST)  

Adds a comment to a users post.  

**Endpoint:** `POST /post/:guid/comments`

**Required Headers:**

* Authentication: Basic creds or 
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
      "id": "93sdf43fm3",
      "host": "http://example.org,
      "url": "http://example.com/author/93sdf43fm3"
     },
    "guid": "af4ffeg3ghfty61",
    "comment": "post text",
    "pubDate": "2015-03-01"
}
```

### Delete a Comment (DELETE)

Delete a comment by id.

**Endpoint:** `DELETE /post/:guid/comments/:comment_guid`

**Required Headers:**

* Authentication: Basic creds or
* Authentication: Token token
* Content-Type: application/json

_Note_: This call will only succeed if an author is calling this on their own comment. Which means that this is only accessible via local node calls.

The Response Body is (JSON) but will be an empty object.
```javascript
{}
```

HTTP Response Codes: (204, 400, 401)

_More Notes_:
If you're interested in retrieving comments for a given post, use `GET /post/:guid` and simply parse out the `"comments":[]` portion of the response.