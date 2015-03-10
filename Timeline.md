### Get Timeline (GET)

Retrieves a list of posts/comments of the author, friends and FOAF, for the authenticated author.

**Endpoint:** /author/timeline

**Required Headers:**

* Authorization: Token {token}

Response Body (JSON)
```javascript
{
posts: [{
    id:1
    text:Awesome post,
    date:1425945600,
    image:null,
    user:{username:bob,
      email:bob@example.org,
      first_name:bob,
      last_name:smith }
    comments: [],
    acl: {permissions:200, shared_users: []}
    },
    ...
  ]
}
```

HTTP Response Codes: (200, 400, 401)

