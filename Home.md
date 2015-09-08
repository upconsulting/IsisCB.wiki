Welcome to the IsisCB wiki!

**[Instructions for alpha testers](https://github.com/upconsulting/IsisCB/wiki/Alpha-Testing)**

Data Transfer
-------------
Set up database:
```shell
python manage.py migrate auth
python manage.py migrate
```

To populate the database from FM XML:

```shell
$ python -Wi manage.py filemaker /path/to/xml/directory
```
