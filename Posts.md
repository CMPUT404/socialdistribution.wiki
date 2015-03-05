### Get Posts (GET)

Retrieves a list of posts for the given user UUID

**Endpoint:** /author/{uuid}/posts

**Required Headers:**

* Content-Type: application/json

Response Body (JSON)
```javascript
{
 [
  {"user":
   {"username": "username",
    "first_name": "firstname",
    "last_name": "lastname"
   },
  "id": 1,
  "text": "post text",
  "date": "2015-03-01",
  "image": null}
 ]
}
```

HTTP Response Codes:

* 200
* 400
