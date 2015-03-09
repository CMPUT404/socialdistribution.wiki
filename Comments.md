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
    "text":"comment text"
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

HTTP Response Codes: (200, 400, 401)

### Follow an author (POST)

Add the currently authenticated user to the list of followers of a user.

**Endpoint:** /author/followers/{username}

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

**Fields:**

* The follower field is mandatory.

Request Body (JSON)
```javascript
{
 "follower":"username",
}
```

Response Body (JSON)
```javascript
{
"follower": "username",
"followee": "username"
}
```

HTTP Response Codes: (201, 400, 401)  

### Unfollow an author (DELETE)

Remove the currently authenticated user to the list of followers of a user.

**Endpoint:** /author/followers/{username}

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

**Fields:**

* The follower field is mandatory.

Request Body (JSON)
```javascript
{
 "follower":"username",
}
```

Response Body (JSON)
```javascript
{
}
```

HTTP Response Codes: (201, 400, 401)  

### Get Friends (GET)

Retrieves a list of friends for the given username.  
Note that friend relationships cannot be explicitly created. They are automatically created when one user follows another and that user follows back. When this occurs the follower relationships are removed and a friend relationship is created. If one of these users unfollows the other the friend relationship is removed and a one way follower relationship is reinstated for the unfollowed user.  

**Endpoint:** /author/friends/{username}

**Required Headers:**

* Content-Type: application/json

Response Body (JSON)
```javascript
{
    friend:"username"
    friendors: [
        "friend_username",
        ...
    ]
}
```

HTTP Response Codes: (200, 400, 401)
