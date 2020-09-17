## Locally restore wagtail postgres database

Get a copy of the dump file and place within fec-cms project root.

cd to project root folder

`cd [fec-cms-project-root-dir]`

Drop current cfdm database

`dropdb cfdm_cms_test`

Create new database

`createdb cfdm_cms_test`

Restore from dump file

`/Library/PostgreSQL/11/bin/pg_restore --dbname cfdm_cms_test --no-acl --no-owner <dump_file_name>`

Go to fec directory (that's where the manage.py file is stored)

`cd fec/`

Run migrate for new database

`./manage.py migrate`

Create user

`./manage.py createsuperuser`

Start-up wagtail app

`./manage.py runserver`