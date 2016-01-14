## Setup

### Setup RapidPro account

[RapidPro](https://rapidpro.io) is used as text messaging service to run surveys in the form of text messages. Create a RapidPro account and get the account API key which you will use in the provisioning step. 

### Setup EUMS

1. (one-time only) Set up the deploy user on the production server.
  * Create a user and give them a password.
  * Edit the /etc/ssh/sshd_config file to allow password authentication.
  * Allow this user to run sudo on any command. Run 'sudo visudo' and add this line to the bottom of the file: 'deployuser ALL=(ALL) NOPASSWD:ALL' (without quotes).
  * Reboot the machine for these changes to apply.
2. (one-time only) Apply labels to the RapidPro flows.
  * Apply the following labels to the corresponding flow:
 
  | Flow | Label Name |
  | ---- | ---------- |
  | IP Flow | IMPLEMENTING_PARTNER |
  | Middle Man / Sub-consignee Flow | SUB_CONSIGNEES |
  | End User Flow | END_USER |
  * **Important Note:** These exact label names are necessary for the EUMS application to work properly.
3. These are the following environment variables that need to be set. Note that for deploying from the CI server, 'Secure Variable?' column refers to whether the variable needs to be set in the Secure Variable section or not in the environment variables section at the top level of that production pipeline:

  | Variable Name | Secure Variable? | Explanation |
  | --- | --- | --- |
  | DEPLOY_USER | No | this is user name you set up in step 1 |
  | DEPLOY_HOST | No | this is the IP of the production server |
  | EUMS_HOST | No | this will be the IP or hostname of the production server |
  | DJANGO_SECRET_KEY | Yes | this should be set to a unique, unpredictable value |
  | RAPIDPRO_API_TOKEN | Yes | this is the token that corresponds to the appropriate RapidPro account that the production server will be talking to |
  | EMAIL_PASSWORD | Yes | we are unsure if this is necessary so can put a random placeholder here for now |
  | VISION_USER | Yes | this is the user name you will use to sync the vision data |
  | VISION_PASSWORD | Yes | this is the password you will use to sync the vision data |
  | VISION_BUSINESS_AREA_CODE | No | this is the business area code you will use to sync the vision data |
  | TIMEZONE | No | the time zone for your instance; you can find time zones [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones) |
  | MAP_LATITUDE | No | the latitude that represents the center latitude of your respective map |
  | MAP_LONGITUDE | No | the longitude that represents the center longitude of your respective map |
  | MAP_LEVEL | No | this is the zoom level for your respective map (countries are usually given a value of around 7 or 8 but this can vary depending on size of country); you can find zoom level explanations [here](http://wiki.openstreetmap.org/wiki/Zoom_levels) |

3a. (Deploying from CI server) Set up a new pipeline for your production deploy.
  * Clone a previous production-like pipeline. Make sure name reflects your new production deploy.
  * Update the environment variables:
    * Within the deploy-qa stage's environment variables, set the EUMS_HOST and DEPLOY_HOST to the appropriate values (see environment variables below).
    * Within your new pipeline's top level environment variables, add your new DJANGO_SECRET_KEY variable to the Secure Variables section.
    * Update the map environment variables in the environment variable section: MAP_LATITUDE, MAP_LONGITUDE, and MAP_LEVEL.
    * Update th
3b. (Deploying from non-CI server) Download the desired artifacts from the EUMS CI server to the machine from where you will deploy (which is different from the production server).
  * Log in to http://41.210.128.38/, go to the desired eums-demo build, and go into the latest 'packaging' stage, and click on the 'packaging-job' job. There you will see a tab called 'Artifacts'.
  * Download all the items within the 'build' directory. Note that you will need to download all the files individually. Make sure that when everything is downloaded, you create the same directory structure that existed on the CI server (i.e. there is a build/ directory with a /deployment directory within it, as well as two files, 'eums_docker_image.tar' and 'install-image-eums.sh', etc.).
  * Make sure all the scripts are executable within the build/ and deployment/ directories.
  * **Map Setup:** Create a folder with the name 'map' and put the map json file into it. Note that the map json file's name must be 'districts.json'. The 'map' directory should be at the same level as the 'build' directory.
4. Set up the appropriate environment variables and run the deploy script.
  * You will need to set the following environment variables that will be used when executing the script:
     * **DEPLOY_USER** - this is user name you set up in step 1
     * **DEPLOY_USER_PASSWORD** - this is the user's password you set up in step 1
     * **DEPLOY_HOST** - this is the IP of the production server
     * **EUMS_HOST** - this will be the IP or hostname of the production server
     * **DJANGO_SECRET_KEY** - this should be set to a unique, unpredictable value (e.g. '3=$_20f=x$+*wp(xm07^8m-n=n2zy+w6hc7u985p@4$wad3q3t', but obviously do not use this one).
     * **RAPIDPRO_API_TOKEN** - this is the token that corresponds to the appropriate RapidPro account that the production server will be talking to
     * **EMAIL_PASSWORD** - we are unsure if this is necessary so can put a random placeholder here for now
     * **VISION_USER** - this is the user name you will use to sync the vision data
     * **VISION_PASSWORD** - this is the password you will use to sync the vision data
     * **VISION_BUSINESS_AREA_CODE** - this is the business area code you will use to sync the vision data
     * **TIMEZONE** - the time zone for your instance; you can find time zones [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones)
     * **MAP_LATITUDE** - the latitude that represents the center latitude of your respective map
     * **MAP_LONGITUDE** - the longitude that represents the center longitude of your respective map
     * **MAP_LEVEL** - this is the zoom level for your respective map (countries are usually given a value of around 7 or 8 but this can vary depending on size of country); you can find zoom level explanations [here](http://wiki.openstreetmap.org/wiki/Zoom_levels)
  * Once environment variables are set, copy the build/deployment/deploy.sh file to your current directory (deploy.sh should be at the same level as build/ directory).
  * Run deploy.sh
  * This should take roughly 10-15 minutes, due to the current size of the Docker image.

## Troubleshooting

Elastic Search is necessary for some of the report pages to function properly. If you find it is not running properly on the production server, this could be because it did not get re-indexed properly on the deploy. To fix this, ssh into the Docker container and follow these steps:

```
cd /opt/app/eums
source ~/.virtualenvs/eums/bin/activate
python manage.py shell_plus < eums/elasticsearch/run_sync.py
```