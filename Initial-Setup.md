Note: these instructions are potentially outdated

# Data Transfer
Set up database:

python manage.py migrate auth
python manage.py migrate

# To populate the database from FM XML:

$ python -Wi manage.py filemaker /path/to/xml/directory