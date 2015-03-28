# Test Files:

In order to run our tests, you'll need to do the following:

```bash
git clone https://github.com/CMPUT404/socialdistribution.git team5
cd team5
./manage migrate
./nodes.py
./manage test [optionally: api.tests.SPECIFIC_TEST_FILE]
```

### Author

| File | Coverage |
|------|---|
| [test_models.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_models.py) | Basic database tests for Author models |
| [test_author_api.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_author_api.py) | Retrieve author details, CRUD for followers, friends and friend requests |
| [test_authentication.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_authentication.py) | Registration, Login and Logout |
| [test_follower_api.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_follower_api.py) | Friend, follow requests |

### Content

| File | Coverage |
|------|---|
| [test_content_api.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_content_api.py) | CRUD test for posts/comments. Permissions to access posts, comments for friends and FoAF |

### Integrations
| File | Coverage |
|------|---|
|[test_integrations.py](https://github.com/CMPUT404/socialdistribution/blob/master/api/tests/test_integrations.py) | Interactions with other networks |