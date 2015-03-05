### Author Friends (GET)

Retrieves a list of an author's friends

**Endpoint:** /author/friends/:username

Response Body (JSON)
```javascript
{
 friend:"username"
 friendors: [
   "friendor_username",
   ...
 ]
}
```
Errors:
```javascript
{
 User not found
}
```
HTTP Response Codes:

* 200
* 400

### Author Friend Requests (GET)

Retrieves a list of an author's friend requests

**Endpoint:** /author/friendrequests/:username

Response Body (JSON)
```javascript
{
 requestee:"username"
 requestors: [
   "requestor_username",
   ...
 ]
}
```
Errors:
```javascript
{
 User not found
}
```
HTTP Response Codes:

* 200
* 400

### Author Followers (GET)

Retrieves a list of an author's followers

**Endpoint:** /author/follower/:username

Response Body (JSON)
```javascript
{
 followee:"username"
 followers: [
   "follower_username",
   ...
 ]
}
```
Errors:
```javascript
{
 User not found
}
```
HTTP Response Codes:

* 200
* 400
