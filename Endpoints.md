# Authentication and Registration

| Call | Endpoint | Purpose |
|------|---|---|
| POST | /author/registration   |  Register an author |
| GET | /author/login | Login an author (basic auth) |
| POST | /author/logout | Logout an author (token auth) |

# Author

| Call | Endpoint | Purpose |
|------|---|---|
| GET | /author/:username | Get details for a specific author |
| GET/POST | /author/profile | Get or change the details for the authenticated author |

# Post and Comment

| Call | Endpoint | Purpose |
|------|---|---|
| GET | /author/timeline | Return post/comments for author, friends, FOAF |
| POST | /author/post | Create a post as the authenticted author |
| GET | /author/:username/posts | Get posts for the passed in username |
| GET | /author/posts/:postid/comments | Get comments with postid |
| POST | /author/posts/:postid/comments | Create a comment at postid |

# Relationship

| Call | Endpoint | Purpose |
|------|---|---|
| GET | /author/friends/:username | Get all friends for username |
| GET | /author/followers/:username | Get all followers for username |
| POST | /author/followers/:username | Create a follower for username |

