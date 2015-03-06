### Requirements (Dependencies)

* `pip install -r requirements.txt` within your virtual environment.

### Installation Instructions

* Ensure that the project dependencies have been satisfied by installing requirements.txt
* Within the Django app's base directory, give manage.py executable permission, with `chmod +x manage.py`
* Currently we are using SQLite3. There is no need to start a database instance. You will, however, have to prepare the database for Django's models, as the db isn't in the repo.

### Database preperation

* Django's ORM will build the database using the models defined within `model.py` that are contained in each module. In the base directory, run `./manage.py migrate` to create the aforementioned models.
* Whenever a model changes, it is neccessary to migrate the database through `./manage.py makemigrations`. It would be good form to makemigrations after every git pull.
* If you run into database model problems, you can revert the database with `./manage.py flush`. However, this will only reset the database to the previous `syncdb` command. To fully delete the database and the migrations, run the included `delete.py` file, which will delete migration directories and the database itself. Once completed, run `./manage.py migrate` again.

### Superuser

* You can create a superuser for interacting with the Django admin page by running `./manage.py createsuperuser`. This is handy for debug purpsoses.

### Running The Server

* Within the base directory run `./manage.py runserver`. The homepage should be viewable in your browser with the ip:port given in the terminal.

### Running Tests

* The testing framework will run all test files that are prefaced with test. eg: `testapi.py`
* Tests can be run through `./manage.py tests`

### Admin interface

* After the server has been started, you can access the admin page through http://{ip:port}/admin
* You need to have previously created a superuser account
