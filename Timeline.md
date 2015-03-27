### Get Timeline (GET)

Retrieves a list of posts/comments of the author, friends and FOAF, for the authenticated author.

**Endpoint:** /author/posts

**Required Headers:**

* Authorization: Token {token}
* Authorization: Basic username:password

Returned values depend on authentication.

Response Body (JSON)
```javascript
{
    "posts":[
        {
            "title":"A post title about a post about web dev",
            "source":"http://lastplaceigotthisfrom.com/post/yyyyy",
            "origin":"http://whereitcamefrom.com/post/zzzzz",
            "description":"This post discusses stuff -- brief",
            "content-type":"text/html",
            "content":"Pst content",
            "author":{
                "id":"9de17f29c12e8f97bcbbd34cc908f1baba40658e",
                "host":"http://127.0.0.1:5454/",
                "displayname":"Lara",
                "url":"http://127.0.0.1:5454/author/9de17f29c12e8f97bcbbd34cc908f1baba40658e"
            },
            "categories":["web","tutorial"],
            "comments":[
                {
                    "author":{
                        "id":"8d919f29c12e8f97bcbbd34cc908f19ab9496989",
                        "host":"http://127.0.0.1:5454/",
                        "displayname":"Greg"
                    },
                    "comment":"Sick Olde English"
                    "pubDate":"Fri Jan  3 15:50:40 MST 2014",
                    "guid":"5471fe89-7697-4625-a06e-b3ad18577b72"
                }
            ]
            "pubDate":"Fri Jan  1 12:12:12 MST 2014",
            "guid":"108ded43-8520-4035-a262-547454d32022"
            "visibility":"PUBLIC"
        }
    ]
}
```

HTTP Response Codes: (200, 400, 401)