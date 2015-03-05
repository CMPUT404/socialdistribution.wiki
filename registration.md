### User Registration (POST)

**Endpoint:** /author/registration/

**Required Headers:**

* Content-Type: application/json

Request Body (JSON)

```javascript
{
 "username":"bsmith",
 "email":"bsmith@example.org",
 "password":"password",
 "first_name":"bill",
 "last_name":"smith".
 "github_username":"awesomecoder",
 "bio":"I'm generic!"
}
```

Response Body (JSON)
```javascript
{
 "uuid": UUID('ac5635ce2f554bc5a398b42df5c0441f')
 "token": "797f027cbbbcdad30399e39f64e00d778b7d0b8e"
}
```

Errors:
```javascript
{
 {'username': [u'Username already exists']}
}
```

HTTP Response Codes:

* 201
    * Created User and UserModel
    * Returns the UUID of the created user
* 400
    * User already exists
    * Failed to include all necessary fields in JSON body


Usernames are unique to users registered on this server, but may conflict with users on other servers.

UUIDs are used when querying users.
