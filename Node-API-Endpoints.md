# Node API Endpoints

This is a list of all API endpoints that can be reached via Basic Auth and Node-To-Node communication. All others are token based and are performed on behalf of a local node Author.

## Author

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /author/:uuid | Get details for a specific author | [[Profiles]] |
| GET/POST | /author/profile | Get or change the details for the authenticated author | [[Profiles]] |

## Post and Comment

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /posts | Returns "PUBLIC" and/or "SERVERONLY" posts depending on authentication | [[Posts]] |
| GET | /author/:id/posts | Get posts for the passed in username | [[Posts]] |

## Friends and Following

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /friends/:author_id/:friend_id | Check if author and id are friends | [[Follow]] |
| GET | /friends/:author_id | Get all friends of the specified author | [[Follow]] |
| POST | /friendrequest | Request friendship with an author | [[Relationships]]
| DELETE | /friendrequest | Unfriend the specified author | [[Relationships]] |

