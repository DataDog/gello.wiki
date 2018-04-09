### Deploying to Heroku

1. Login with your heroku credentials

```bash
heroku login
```

2. Create your application

```bash
heroku apps:create --buildpack heroku/python
```

3. Add redis add-on for celery worker

```bash
heroku addons:create heroku-redis -a your_app_name
```

4. Add PostgreSQL add-on for database

```bash
heroku addons:create heroku-postgresql
```

5. Verify `REDIS` and `DATABASE` exist

```bash
heroku addons
```

![Addons](https://github.com/DataDog/gello/blob/master/images/heroku_addons.png)

6. Configure your environment variables

```bash
# NOTE: for heroku, you do not need to set the `DATABASE_URL` or `REDIS_URL`
# environment variables, since they are set automatically with the addons
heroku config:set ADMIN_EMAIL=email@email.com
heroku config:set ADMIN_PASSWORD=some_password
heroku config:set GITHUB_API_TOKEN=your_github_api_token
heroku config:set GITHUB_ORG_LOGIN=the_name_of_your_organization
heroku config:set TRELLO_ORG_NAME=your_trello_organization_name
heroku config:set TRELLO_API_KEY=your_trello_public_key
heroku config:set TRELLO_API_TOKEN=a_trello_token_you_generate
```

7. Push the code to heroku

```bash
git push heroku master
```

8. Start the celery worker on a dyno

```bash
heroku ps:scale worker=1
```

9. Open the application
```bash
heroku open
```
