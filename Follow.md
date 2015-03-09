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

Retrieves a list of friends for the given username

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

