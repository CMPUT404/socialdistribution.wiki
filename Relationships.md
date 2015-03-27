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

### Assert Friendship (GET)

**Endpoint:** /friends/:author_id/:friend_id

Response Body (JSON)

```javascript
{"query":"friends",
 "authors":[
   "9de17f29c12e8f97bcbbd34cc908f1baba40658e",
   "8d919f29c12e8f97bcbbd34cc908f19ab9496989"
   ],
 "friends":"YES"
}
```

### Friend Request (POST)

**Endpoint:** /friendrequest

```javascript
{"query":"friendrequest",
  "author":{
    "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
    "host":"http://127.0.0.1:5454/",
    "displayname":"Greg"
  },
  "friend": {
    "id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
    "host":"http://127.0.0.1:5454/",
    "displayname":"Lara",
    "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
  }
}
```

### Follow Author (GET)

**Endpoint:** /author/:author_id/follow/:follower_id

Follows the specified follower_id and returns a list of who the author is following.

Response Body
```javascript
{
  "following":[
    {"id":"5cd09f3b5a1240b08b2025aadd8367f3",
     "host":"http://localhost:8000/",
     "displayname":"follower_name",
     "url":"http://localhost:8000/author/5cd09f3b5a1240b08b2025aadd8367f3"
    }
   ]
}
```

### Get Following (GET)

**Endpoint:** author/:author_id

Response body is the same as the follow author call above.

### Delete Following Relationship (DELETE)

**Endpoint:** /author/:author_id/follow/:follower_id

Deletes the follower_id from the list of authors that author_id is following. Then returns a list of who author_id is following, in the same format as the follow author call above.