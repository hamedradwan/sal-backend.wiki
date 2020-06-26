Deployment Instructions to [Heroku](https://www.heroku.com/) cloud platform via GIT

In `heroku-branch` branch
1. Create new heroku app
2. Add the heroku app git remote to the project
3. Add [Heroku PostgreSQL](https://elements.heroku.com/addons/heroku-postgresql) to your Heroku app
4. Set `CLIENT_ID` and `CLIENT_SECRET` heroku environment variables to your auth0 management API credentials. And set `FLASK_APP` to `backend.app`
5. Push the `heroku-branch` to heroku master branch via `git push heroku heroku-branch:master`
6. Run `heroku run flask db upgrade` to upgrade your heroku app database.

Congratulations, now the app should be successfully deployed to Heroku
> **_Note_**: `heroku-branch` is a clone of the master branch but the `build` directory in frontend is not ignored by git, the `requirements.txt` file is copied to the project root directory and Heroku `Procfile` has been created in the project root directory
