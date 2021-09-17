## Prerequisites
This Project requires [Python](https://www.python.org/) 3.7+ and [PostgreSQL](https://www.postgresql.org/) 11+

## Local Development

1. (Optional) In the project root directory, create a python virtual environment it by running the command below:
   ```
   python3 -m venv venv
   ```
   Then activate it by running:
   for mac & linux:
   ```
   source venv/bin/activate
   ```
   for windows:
   ```
   ./venv/scripts/activate
   ```
2. Install python requirements by running the command below:
   ```
   pip3 install -r requirements.txt
   ```
3. Copy `.env.example` file to the root directory as `.env` and then update DATABASE_URL within it to be a valid [SQLAlchemy](https://www.sqlalchemy.org/) database URI
   > **Note:** mailing will not work unless you provide the application with a valid MAIL_USERNAME & MAIL_PASSWORD, you can update them to use your personal email and password but make sure to also update [flask-mail](https://pythonhosted.org/Flask-Mail/) related config in `config.py` to use your mail provider server & port

4. Now you could run `flask run` in your project root directory and voila, you now have the API endpoints functioning on your local database.

   For production use [Gunicron](https://gunicorn.org/) server instead of flask by running the below command:
   ```
   gunicron -b 0.0.0.0:80 "app:create_app()"
   ```

## Testing API endpoints
This projects uses python unittest module for testing flask endpoints. All the tests are located In `tests` module.

### Running tests
After following the steps shown in [Local Development](#local-development), run the following command:
```
python3 -m unittest tests
```
> **Note**: In case you interrupted running tests or errors have been raised while they are running, please remove the generated `test.db` in tests module as this probably means that the database have not been cleaned probably and IngerityError will be raised if you tried to run the tests again.
