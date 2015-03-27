### Get Profile (GET)

Retrieves currently authenticated profile

**Endpoint:** /author/profile
**Required Headers:**

* Authorization: Token {token}

Response Body (JSON)
```javascript
{
  "id": "343241fsd43fsds",
  "displayname": "bobsmith",
  "first_name": "bob",
  "last_name:"smith",
  "github_username": "programmer_bob",
  "bio": "Bobs awesome bio",
  "host": "http:127.0.0.1:8000",
  "url": "http:127.0.0.1:8000/author/343241fsd43fsds"
}
```

HTTP Response Codes: (200, 400, 401)

### Get Author Details (GET)

Gets authors details. The same response as above, but for public profiles. Will also include `"posts":[]` which may or may not contain posts based on your authentication and permissions.

**Endpoint:** /author/:uuid

**Required Headers:**

* Authorization: Token {token} or
* Authorization: Basic




