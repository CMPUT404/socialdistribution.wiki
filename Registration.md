### User Registration (POST)

**Endpoint:** /author/registration/

**Required Headers:**

* Content-Type: application/json

Request Body Required (JSON)

```javascript
{
 "username":"bsmith",
 "password":"password",
}
```

Request Body Optional (JSON)
```javascript
{
 "email":"bsmith@example.org",
 "first_name":"bill",
 "last_name":"smith",
 "github_username":"awesomecoder",
 "bio":"I'm generic!"
}
```

Response Body (JSON)
```javascript
{
 "token": "797f027cbbbcdad30399e39f64e00d778b7d0b8e"
}
```

HTTP Response Codes: (201, 400)

Usernames are unique to users registered on this server, but may conflict with users on other servers.

