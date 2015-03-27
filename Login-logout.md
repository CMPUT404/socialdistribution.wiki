### User Login (GET)

**Endpoint:** /author/login/

**Required Headers:**

* Authorization: Basic username:password  (note: base64 encoded)

Response Body (JSON)
```javascript
{
 "token":"797f027cbbbcdad30399e39f64e00d778b7d0b8e"
 "author":{
   "id":"d9d39447a89e4d438b353e6b240dfb22",
   "displayname":"bob",
   "email":"bob@example.org",
   "first_name":"bob",
   "last_name":"smith",
   "github_username":"bsmith",
   "bio":"Bob's bio",
   "url":"http://examples.com/author/d9d39447a89e4d438b353e6b240dfb22",
   "image":"",
   "friends":[]
   }
}
```

HTTP Response Codes: (200, 400, 401)

### User Logout (POST)

**Endpoint:** /author/logout/

**Required Headers:**

* Authorization: Token {user's generated token}

Response Body (JSON)
```javascript
{
 "success": "Successfully logged out."
}
```

HTTP Response Codes: (200, 400)