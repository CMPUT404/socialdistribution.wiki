# Authentication and Registration

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| POST | /author/registration   |  Register an author | [[Registration]] |
| GET | /author/login | Login an author (basic auth) | [[Login-Logout]] |
| POST | /author/logout | Logout an author (token auth) | [[Login-Logout]] |

# Author

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /author/:uuid | Get details for a specific author | [[Profiles]] |
| GET/POST | /author/profile | Get or change the details for the authenticated author | [[Profiles]] |

# Post and Comment

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /author/timeline | Return post/comments for author, friends, FOAF | [[Timeline]] |
| POST | /author/post | Create a post as the authenticted author | [[Posts]] |
| GET | /author/:uuid/posts | Get posts for the passed in username | [[Posts]] |
| GET | /author/posts/:postid/comments | Get comments with postid | [[Comments]] |
| POST | /author/posts/:postid/comments | Create a comment at postid | [[Comments]] |
| DELETE | /author/posts/:postid/comments | Delete a comment at postid | [[Comments]] |

# Relationship

| Call | Endpoint | Purpose | Wiki |
|------|---|---|---|
| GET | /author/friends/:username | Get all friends for username | [[Follow]] |
| GET | /author/followers/:username | Get all followers for username | [[Follow]] |
| POST | /author/followers/:username | Create a follower for username | [[Relationships]] |

