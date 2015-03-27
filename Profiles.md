### User Details (GET)

**Endpoint:** /author/:uuid

**Required Headers:**

* Authorization: Basic username:password
* Authorization: Token token

* Content-Type: application/json

Request Body Required (JSON)

```javascript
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
   "posts":[],
   "following":[],   
   "friends":[],
   "requests":[],
   "pending":[],
}
```

Note on response:
* Posts returned depend on permissions.
* Friends, following and requests are only available when a user requests their own profile.