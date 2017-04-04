#Restore wagtail postgres database in dev, staging and production.

download [cg-migrate-db](https://github.com/18F/cg-migrate-db)

target env you want to export


```
# Make sure you have the variables you need
cf clean-export-config

# this will load an app
cf export-data
# select what you want

# downloads the data
cf download-backup data

#rename file to something meaningful
```
upload data
```
# target the space you wan to upload to

# check apps
cf apps

cf import-data
# select service to restore ie. staging cms


```

Restore from dump file

pg_restore --dbname cfdm_cms_test --no-acl --no-owner <dump_file_name>

Go to fec directory (that's where the manage.py file is stored)

cd fec/

Run migrate for new database

./manage.py migrate

Create user

./manage.py createsuperuser

Start-up wagtail app

./manage.py runserver