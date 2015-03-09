# Authentication and Registration

* POST /author/registration/
* POST /author/login/
* POST /author/logout/

# Author

* GET /author/{username}

# Post and Comment

* POST /author/post
* GET /author/{username}/posts
* GET /author/posts/{postid}/comments  
* POST /author/posts/{postid}/comments  

# Relationship

* GET /author/friends/{username}
* GET /author/followers/{username}
* POST /author/followers/{username}
