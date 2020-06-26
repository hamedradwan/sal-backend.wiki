# Getting Started
This Project requires [Python](https://www.python.org/) 3.6+, [Node](https://nodejs.org/) 12+ and [PostgreSQL](https://www.postgresql.org/) 11+

## Local Development
### Without Auth0
In `without-auth` branch (run `git checkout without-auth` in your project root dir to head over to it)
> **_Note_**: `without-auth` branch is just a clone of dev branch but without the use of auth module so you can play around with API and test its endpoints without the headache of authentication and authorization just yet
1. Install python requirements by running `pip3 install -r backend/requirements.txt` in the project root directory.

    You could also use python [venv](https://docs.python.org/3/library/venv.html) module which is the best practice but it's not required
2. Set `FLASK_APP` environment variable to be `backend.app` and `DATABASE_URL` to be a valid Flask-SQLAlchemy database URI. Learn about Flask-SQLAlchemy database URI [here](https://flask-sqlalchemy.palletsprojects.com/en/2.x/config/#connection-uri-format)

3. Now you could run `flask run` in your project root directory and voila, you now have the API endpoints functioning on your local database (`http://localhost:5000/api` is the base url for the API)

4. Now open a new terminal, head over to frontend directory where you will
    * First install required node packages via `npm install`
    * Then `npm run`, and you're good to go
> **_Note_**: There will be no users info in the app UI since there is no **Auth0** config in the branch you're currently on. Also some functionality like deleting questions would not work from frontend, since the frontend has no way to tell if you're the owner of the question or not (but you still can perform these actions using the API itself)
### With Auth0
In `master` Branch
1. Edit `auth0_config.json` and in frontend/src to Include your own auth0 domain, client_id and audience (learn more [here](https://auth0.com/docs/libraries/auth0-spa-js))
2. Edit auth module in backend to Include your own domain and audience
3. Set `CLIENT_ID` and `CLIENT_SECRET` environment variables to your auth0 management api credentials (learn more [here](https://auth0.com/docs/api/management/v2/get-access-tokens-for-production#example-python-implementation))
4. Follow the steps in **Without Auth** section and afterwards you will have a fully function app.

## Production Build
After going through all the steps in development phase
1. navigate to the frontend directory and run `npm run build` to build all frontend files into build directory
2. Afterwards navigate to the project root directory and run `gunicorn -b 0.0.0.0:80 "backend.app:create_app()"`

Congratulations, now you have a production build of the app running on `http://localhost`

## Testing API endpoints
This projects uses python unittest module for testing flask endpoints. All the tests are located In `test` module in backend.

### Running tests
In `without-auth` brach
1. In backend.test module, Inside SalTestCase, Edit `database_uri` to be a valid local database uri
2. Run `python -m unittest backend.test` in project root directory to test all Sal API endpoints
