### Get Posts (GET)

Retrieves a list of posts made by the author with `id`

**Endpoint:** `GET /author/:id/posts`

**Required Headers:**

* Authentication: Token token or
* Authentication: Basic creds
* Content-Type: application/json

Response Body (JSON)
```javascript
{
 "posts":[
    {
      "author":{
        "displayname": "username",
        "id": "md9vdionuads",
        "host": "http://example.org",
        "url": "http://example.com/author/md9vdionuads"
      },
      "guid": "dsf324g21",
      "text": "post text",
      "pubDate": "2015-03-01",
      "image": null
      "text":"post text",
      "visibility": "FOAF",
      "comments":[]
    },
    ...
  ]
}
```

HTTP Response Codes: (200, 400, 401)

### Create Post (POST)

Create a post for the currently authenticated user. Only available on our local node Token auth system.

**Endpoint:** `POST /post`

**Required Headers:**

* Authentication: Token token
* Content-Type: application/json

**Fields:**

* The text field is mandatory.
* user, id and date are ready_only and will be accepted but not used.

Request Body (JSON)
```javascript
{
    "title": "Cool Title!",
    "text": "post message",
    "visibility": "PUBLIC"
}
```

Response Body (JSON)
```javascript
{
    "visibility": "PUBLIC",
    "author":{
      "displayname": "username",
      "id": "939zxncic9",
      "host": "http://example.org",
      "url": "http://example.com/author/939zxncic9"
    },
    "guid": "wqe2dfwc23wfsf1",
    "text": "post text",
    "pubDate": "2015-03-01",
    "image": null
    "text": "post text",
    "comments":[]
}
```

HTTP Response Codes: (201, 400, 401)
