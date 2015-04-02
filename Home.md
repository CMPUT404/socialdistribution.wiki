# Welcome to the socialdistribution wiki!

[[Project Part 2]]

[Foreign Node Integration Issues](https://github.com/CMPUT404/socialdistribution/issues/228)

### API Overview:

Our REST API is reachable at: `http://socshizzle-api.herokuapp.com:80/`. <br/>
For your convenience we've implemented a test set of credentials over Basic Auth for the Base64 encoded combination: `test:test`. If you're a connecting node, please contact us so we can provision you your own node credentials. If you already have been given these, you will be base 64 encoding your "username:password" combination.

_Local Testing_:
We assume that if you have valid credentials, we will not need to validate your incoming host. However if you are running our server locally you will need to first run `./manage migrate` after cloning and then `./nodes.py` to populate the database with the test credential set.

_Admin Console_:
For your convenience, you can also access our admin panel with the credential set: `soschizzle:tropicalearthquake`.

For a full list of reachable node api endpoints and their methods, go here: [[Node-API-Endpoints]]

Below is a more in-depth explanation of each call that can be processed by our API. Some of which are for our app only and will be designated as such if the only authorization header available on the call is `Token`.

* [[Registration]]
* [[Login/logout]]
* [[Posts]]
* [[Timeline]]
* [[Relationships]]
* [[Comments]]
* [[Profiles]]

### Mockups:

* [[Images]]

### Testing:

* [[Testing Overview]]

### Django:

* [[Managing Django]]