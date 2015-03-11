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
   "id":"commentid",
   "text": "comment text",
   "date": 1425943615,
   "user":{
       "username":"User_A",
       "first_name":"firstname",
       "last_name":"lastname"
   }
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
