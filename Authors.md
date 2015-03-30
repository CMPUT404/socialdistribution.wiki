### Get Author List (GET)

_Note_: For convenience this call will also bundle in a list of `"posts":[]` and `"friends":[]` that are viewable to the authenticated caller based on permissions. For an example of what that might look like, see [[Posts]].

**Endpoint:** `GET /authors`

**Required Headers:**

* Authorization: Token {token} or
* Authorization: Basic {creds}

Response Body (JSON)
```javascript
{
    [
       {"id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
       "host":"http://127.0.0.1:5454/",
       "displayname":"Lara",
       "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
       "friends": [
           {
               "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
               "host":"http://127.0.0.1:5454/",
               "displayname":"Greg",
               "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
           }
       ],
       # Might be blank
       "github_username": "lara",
       "first_name": "Lara",
       "last_name": "Smith",
       "email": "lara@lara.com",
       "bio": "Hi, I'm Lara"
       },
       ...
    ]
}
```

HTTP Response Codes: (200, 400, 401)


### Get Author Details (GET)

_Note_: For convenience this call will also bundle in a list of `"posts":[]` and `"friends":[]` that are viewable to the authenticated caller based on permissions. For an example of what that might look like, see [[Posts]].

**Endpoint:** `GET /author/:id`

**Required Headers:**

* Authorization: Token {token} or
* Authorization: Basic {creds}

Response Body (JSON)
```javascript
{
  "id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "host":"http://127.0.0.1:5454/",
  "displayname":"Lara",
  "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e",
  "friends": [
    {
      "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
      "host":"http://127.0.0.1:5454/",
      "displayname":"Greg",
      "url": "http://127.0.0.1:5454/author/8d919f29c12e8f97bcbbd34cc908f19ab9496989"
    }
  ],
  # Might be blank
  "github_username": "lara",
  "first_name": "Lara",
  "last_name": "Smith",
  "email": "lara@lara.com",
  "bio": "Hi, I'm Lara"
}
```

HTTP Response Codes: (200, 400, 401)




