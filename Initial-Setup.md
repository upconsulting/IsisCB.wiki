Note: these instructions are potentially outdated

## Data Transfer
Set up database:
```shell
python manage.py migrate auth
python manage.py migrate
```

## To populate the database from FM XML:
```shell
$ python -Wi manage.py filemaker /path/to/xml/directory
```