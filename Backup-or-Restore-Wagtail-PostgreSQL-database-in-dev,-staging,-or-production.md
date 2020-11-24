This process requires the [cf-service-connect](https://github.com/18F/cf-service-connect) plugin that folks on the cloud.gov team have developed for Cloud Foundry.  Please make sure you have the latest version installed before starting.  If you need to update the plugin, you need to uninstall it first before you can install the new version.  To uninstall a plugin, run this command:

```bash
cf uninstall-plugin <plugin name>
```

Then follow the installation instructions found in the plugin's documentation.

For example,for version 1.1.0 of the plugin on a MacOS system:
```bash
cf install-plugin https://github.com/18F/cf-service-connect/releases/download/1.1.0/cf-service-connect-darwin-amd64
```


## Step 1:  Exporting data

```bash
# Target the environment you're exporting from
cf target [-o <org name>] -s <space name>

# Check to see if a SERVICE_CONNECT service key already exists.
# (find the services with `cf services` - look for the aws-rds service bound to the cms) 
cf service-keys <service name> 

# If a key exists, remove it first before starting
cf delete-service-key <service name> SERVICE_CONNECT

# In a separate shell window, connect to the service to setup a direct SSH tunnel and leave it running
# note the credentials and connection info given in the output
cf connect-to-service -no-client cms <service name>

# Back in the original window, dump the database outside of the fec-cms directory
# using the credentials provided in the SSH tab
/Library/PostgreSQL/11/bin/pg_dump -F c --no-acl --no-owner -f fec_cms_gov_cloud_prod_<date>.dump postgres://<username>:<password>@<host>:<port>/<name>

# In the window with the SSH Tunnel, close the SSH tunnel
Ctrl+C

# Back in the original window, remove the SERVICE_CONNECT service key to keep things clean
cf delete-service-key <service name> SERVICE_CONNECT
```

Once these steps are complete, you may also want to upload a copy of the backup to the Drive folder.

## Step 2:  Importing data

```bash
# Target the environment you're restoring into
cf target [-o <org name>] -s <space name> 

# Check to see if a SERVICE_CONNECT service key already exists
# (find the services with `cf services` - look for the aws-rds shared-psql service)
cf service-keys <service name> 

# If a key exists, remove it first before starting
cf delete-service-key <service name> SERVICE_CONNECT

# Check the current running applications
cf apps

# Unbind the database service connected to the app you're working with
cf us cms <service name>

# Delete the database service
cf ds <service name>

# Recreate the database service
# To see all available service plans, run cf marketplace
# Note:  Only production should have something other than shared-psql
cf cs aws-rds <service plan> <service name>

# rebind the service to the app
cf bs cms <service name>

# In a separate shell window, connect to the service to setup a direct SSH tunnel and leave it running
# note the credentials and connection info given in the output
cf connect-to-service -no-client cms <service>

# back in the original window, restore the database. 
# It's common to see "Error while INITIALIZING" errors - don't be alarmed
# We now use PostgresSQL 11 for restore. This needs to be downloaded
/Library/PostgreSQL/11/bin/pg_restore --dbname postgres://<username>:<password>@<host>:<port>/<name> --no-acl --no-owner <file name>

# In the window with the SSH Tunnel, close the SSH tunnel
Ctrl+C

# Back in the original window, remove the SERVICE_CONNECT service key to keep things clean
cf delete-service-key <service name> SERVICE_CONNECT

# Restage the app associated with the service
# Don't worry about downtime because the application will throw errors 
# until the database is rebound to the app anyway.
cf restage cms
```