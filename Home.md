# Welcome to the socialdistribution wiki!

[[Project Part 2]]

### API Overview:

Our REST API is reachable at: `http://socshizzle-api.herokuapp.com:80/`. <br/>
For your convenience we've implemented a test set of credentials over Basic Auth for the Base64 encoded combination: `test:test`. If you're a connecting node, please contact us so we can provision you your own node credentials.

Furthermore, we assume that if you have valid credentials, we will not need to validate your incoming host so there is no need to add anything to our admin panel if you are developing locally.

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