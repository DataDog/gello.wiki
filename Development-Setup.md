### macOS Development Setup

1. Install the pip package manager

```bash
sudo easy_install pip
```

2. Install [Pyenv with brew](https://github.com/pyenv/pyenv#homebrew-on-mac-os-x)

```bash
brew update
brew install pyenv pyenv-virtualenv
```

3. Install Python 3.6.4 with Pyenv

```bash
pyenv install 3.6.4
```

4. Create and activate `virtualenv` with Python 3.6.4

```bash
pyenv virtualenv 3.6.4 v-3.6.4
pyenv activate v-3.6.4
```

5. Install the dependencies

```bash
pip install pipenv
pipenv install
```

6. Create a PostgreSQL database

```bash
createdb your_postgresql_database_name
```

7. Run the database migrations

```bash
python manage.py db upgrade
```

8. Run the deployment command to fetch API Data and create the admin user

```bash
python manage.py deploy
```

9. In one terminal, start the worker

```bash
pyenv activate v-3.6.4
celery worker -A celery_worker.celery --loglevel=info
```

10. In another terminal, run the server

```bash
pyenv activate v-3.6.4
python run.py
```

### Unit Tests

Unit tests may be run with:

```bash
python manage.py test
```

### Coverage Reports

Coverage reports may be generated with:

```bash
coverage run --source=app manage.py test
coverage report
```