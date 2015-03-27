### Author Friends (GET)

Retrieves a list of an author's friends

**Endpoint:** /author/friends/:username

Response Body (JSON)
```javascript
{
 friend:"username"
 friendors: [
   "friendor_username",
   ...
 ]
}
```

HTTP Response Codes: (200, 400)

### Author Friend Requests (GET)

Retrieves a list of an author's friend requests

**Endpoint:** /friendrequest

Response Body (JSON)
```javascript
{
 requestee:"username"
 requestors: [
   "requestor_username",
   ...
 ]
}
```

HTTP Response Codes: (200, 400)

### Author Followers (GET)

Retrieves a list of an author's followers

**Endpoint:** /author/follower/:username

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

HTTP Response Codes: (200, 400)

### Bulk Check Friendships (GET)

**Endpoint:** /friends/:author_id

Response Body (JSON)

Example request
```javascript

{"query": "friends",
 "author": "42041abfb35445358f1750760f816602",
 "authors": ["aca32afd9d214489a9a22a9144f02de0", 
             "f08fe501d04a4c9195023de86426d04d",
             "ab619e7aa51a49c3a3b46f3e53897c59"]
}

```

Example Response
```javascript

{"query": "friends",
 "author": "42041abfb35445358f1750760f816602",
 "friends": ["aca32afd9d214489a9a22a9144f02de0",
            "f08fe501d04a4c9195023de86426d04d"]
}
```