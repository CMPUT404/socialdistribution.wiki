
### Format for Access Control List
Example ACL Object
```javascript
{
'permissions':500, 'shared_users':["user_a", "user_b", "user_c"]
}
```

What it looks like in a Request Body when submitted with a Post
```javascript
{ "text":TEXT, 
  "id":4, 
  "date":"2015-01-01",
  "acl":
  {
    'permissions':500, 'shared_users':["user_a", "user_b", "user_c"]
  }
}
```

## Access Control List Permission Mappings
- 100: Object is private to only the author
- 200: Object is publicly accessible
- 300: Object is only accessible by friends of authors
- 301: Object is only accessible by friends on author who are on same host as author
- 302: Object is only accessible by friends of author and friends of friends of author
- 500: Object is only accessible by users specified in the shared_users list
