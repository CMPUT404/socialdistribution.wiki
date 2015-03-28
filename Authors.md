### Get Author Details (GET)

Gets specified author details. Will also include `"posts":[]` which may or may not contain their posts based on your authentication and permissions.

**Endpoint:** `GET /author/:id`

**Required Headers:**

* Authorization: Token {token} or
* Authorization: Basic {creds}

Response Body (JSON)
```javascript
{
  "id": "343241fsd43fsds",
  "displayname": "bobsmith",
  "first_name": "bob",
  "last_name":"smith",
  "github_username": "programmer_bob",
  "bio": "Bobs awesome bio",
  "host": "http:127.0.0.1:8000",
  "url": "http:127.0.0.1:8000/author/343241fsd43fsds",
  "posts": []
}
```

HTTP Response Codes: (200, 400, 401)




