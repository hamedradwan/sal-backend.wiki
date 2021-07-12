## Heroku Deployment
Deploying the app to [Heroku](https://www.heroku.com/) cloud platform via GIT:

1. Create new heroku app.
2. Add the heroku app git remote to the project.
3. Add [Heroku PostgreSQL](https://elements.heroku.com/addons/heroku-postgresql) to your Heroku app.
4. Set all environment variables founded in `.env.example` in Heroku [Config Vars](https://devcenter.heroku.com/articles/config-vars) (except for DATABASE_URL as this is set manually by Heroku PostgreSQL).
5. Push the master branch to heroku master branch via the following command:
   ```
   git push heroku master
   ```
6. Run the following commands to upgrade and seed your app database:
   ```
   heroku run flask db upgrade
   heroku run flask db_seed
   ```

Congratulations, now the app should be successfully deployed to Heroku.
