#Restore wagtail postgres database in dev, staging and production.

* download [cg-migrate-db](https://github.com/18F/cg-migrate-db)
* download [cf-service-connect](https://github.com/18F/cf-service-connect)

target env you want to export


```
# Make sure you have the variables you need
cf clean-export-config

# this will load an app
cf export-data
# select what you want

# downloads the data
cf download-backup-data

#rename file to something meaningful
mv download_file <something meaningful>
```

Import the data

```
# target the space you wan to upload to

# check apps
cf apps

# unbind the database service connected to the app you're working with
cf us <app name> <service name>

# delete the database service
cf ds <service name>

# recreate the database service
cf cs aws-rds shared-psql <service name>

# rebind the service to the app
cf bs <app name> <service name>

# in a separate shell window, connect to the service to setup a direct SSH tunnel and leave it running
# note the credentials and connection info given
cf connect-to-service -no-client <app name> <service>

# back in the original window, restore the database
pg_restore --dbname postgres://<username>:<password>@<host>:<port>/<name> --no-acl --no-owner <file name>

# Once the restore is done, exit it out of the SSH tunnel in the other window with Ctrl+C
# In the original window, restage the app
cf restage <app name>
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