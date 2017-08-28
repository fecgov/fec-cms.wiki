# Restore wagtail postgres database in dev, staging and production.

This process requires two Cloud Foundry plugins that folks on the cloud.gov team have developed for Cloud Foundry.  Please make sure you have the latest versions of these installed before starting:

* [cg-migrate-db](https://github.com/18F/cg-migrate-db)
* [cf-service-connect](https://github.com/18F/cf-service-connect)

If you need to update one or both of the plugins, you need to uninstall the plugin first before you can install the new one.  To uninstall a plugin, run this command:

```bash
cf uninstall-plugin <plugin name>
```

Then follow the installation instructions found in the plugin's documentation.

## Step 1:  Exporting data

```bash
# Target the environment you're exporting from
cf target [-o <org name>] -s <space name>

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

## Step 2:  Importing data

```bash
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