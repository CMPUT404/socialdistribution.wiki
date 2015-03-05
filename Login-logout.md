### User Login (POST)

**Endpoint:** /author/login/

**Required Headers:**

* Content-Type: application/json

Request Body (JSON)

```javascript
{
 "username":"bsmith",
 "password":"password"
}
```

Response Body (JSON)
```javascript
{
 "token":"797f027cbbbcdad30399e39f64e00d778b7d0b8e"
}
```

HTTP Response Codes

* 200
* 400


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

HTTP Response Codes:

* 200
* 400
