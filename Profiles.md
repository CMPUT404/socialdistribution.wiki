### Get Profile (GET)

Retrieves currently authenticated profile

**Endpoint:** /author/profile
**Required Headers:**

* Authorization: Token {token}

Response Body (JSON)
```javascript
{
  id:1,
  displayname:bobsmith,
  email:bob@example.org,
  first_name:bob,
  last_name:smith,
  github_username:programmer_bob,
  bio:Bob's awesome bio,
  host:http:127.0.0.1:8000,
  url:http:127.0.0.1:8000/author/1
}
```

HTTP Response Codes: (200, 400, 401)

### Get Author Details (GET)

Gets authors details. The same response as above, but for public profiles, and doesn't require authentication.

**Endpoint:** /author/:uuid

**Required Headers:**

* Authorization: Token {token}




