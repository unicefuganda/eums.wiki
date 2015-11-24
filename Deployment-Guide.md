## Setup

### Setup Mailgun account

1. [Mailgun](http://www.mailgun.com/) is used for sending and tracking emails within the system. Visit [this](http://www.mailgun.com/) URL and create an account. Get the account API key which you will use in the following steps.

### Setup RapidPro account

[RapidPro](https://rapidpro.io) is used as text messaging service to run surveys in the form of text messages. Create a RapidPro account and get the account API key which you will use in the provisioning step. 

### Setup EUMS

1. (one-time only) Set up the deploy user on the production server.
  * Create a user and give them a password.
  * Edit the /etc/ssh/sshd_config file to allow password authentication.
  * Allow this user to run sudo on any command. Run 'sudo visudo' and add this line to the bottom of the file: 'deployuser ALL = NOPASSWORD: ALL' (without quotes).
  * Reboot the machine for these changes to apply.
2. Download the desired artifacts from the EUMS CI server to the machine from where you will deploy (which is different from the production server).
  * Log in to http://41.210.128.38/, go to the desired eums-demo build, and go into the latest 'packaging' stage, and click on the 'packaging-job' job. There you will see a tab called 'Artifacts'.
  * Download all the items within the 'build' directory. Note that you will need to download all the files individually. Make sure that when everything is downloaded, you create the same directory structure that existed on the CI server (i.e. there is a build/ directory with a /deployment directory within it, as well as two files, 'eums_docker_image.tar' and 'install-image-eums.sh', etc.).
  * Make sure all the scripts are executable within the build/ and deployment/ directories.
3. Set up the appropriate environment variables and run the deploy script.
  * You will need to set the following environment variables that will be used when executing the script:
     * DEPLOY_USER - this is user name you set up in step 1
     * DEPLOY_USER_PASSWORD - this is the user's password you set up in step 1
     * DEPLOY_HOST - this is the IP of the production server
     * CONTACTS_HOST - this will also be the IP of the production server (the Contacts service is currently deployed on same server as EUMS)
     * RAPIDPRO_API_TOKEN - this is the token that corresponds to the appropriate RapidPro account that the production server will be talking to
     * EMAIL_PASSWORD - We are unsure if this is necessary so can put a random placeholder here for now.
  * Once environment variables are set, copy the build/deployment/deploy.sh file to your current directory (deploy.sh should be at the same level as build/ directory).
  * Run deploy.sh
  * This should take roughly 10-15 minutes, due to the current size of the Docker image.
4. Your server will be running at this point, but there is an issue with the Postgres db on initial setup. See below for the current workaround until a longer fix can be implemented.

## Workaround for the Postgres issue

On a first time deploy, the Postgres database does not get set up properly, therefore the EUMS application will not be running properly on your production server. The main issue is that the postgres initdb script did not run. Once this script is run, we can start up postgres and then create the eums db with appropriate data. Below are the steps for doing this. Note that this workaround is one-time thing only and once completed, the Postgres will be running fine on subsequent deploys.

1. ssh into the production server.
2. ssh into the running Docker container with the following command: `ssh -p 50000 root@127.0.0.1` (please ask the admin for the password into the Docker container).
3. Note that Postgres is not running as the data directory never got initialized.
4. To fix this, first switch to the Postgres user: `su - postgres`
5. Next, make the appropriate directories: `mkdir -p /var/lib/postgresql/9.3/main`.
6. Run the init script with this command: `/usr/lib/postgresql/9.3/bin/initdb -D /var/lib/postgresql/9.3/main/`
7. Switch back to the root user.
8. Within supervisorctl, start postgres.
9. Once started, switch back to the postgres user and create the ‘eums’ db along with setting it up with the appropriate data.
  * Create the 'eums' database with the postgres user - `createdb eums -O postgres`
  * Run the migrations as the root user - `cd /opt/app/eums; source ~/.virtualenvs/eums/bin/activate; python manage.py migrate`
  * Create the superuser - `python manage.py createsuperuser`
  * Setup the permissions - `python manage.py setup_permissions`
  * Load up the flows and questions - `python manage.py shell_plus < eums/fixtures/load_flows_and_questions.py`

## Configuring the dashboard map

One of the main features of EUMS is having a map on the main dashboard page for the appropriate country. In order to configure this map properly, please refer to the [Map setup guide](https://github.com/unicefuganda/eums/blob/master/settingup-eums-maps.md).

## Import VISION data

At this point you can import VISION data via the VISION import screen within EUMS. Refer to the [VISION import guide](VISION-Import-Guide) on how to import VISION data into EUMS.

## Set up the Contacts service
Follow the deployment instructions [here](https://github.com/unicefuganda/contacts) in order to get the contacts service up and running, as well as populating the contacts collection with an initial set of contacts. 

## A Note on mapping EUMS flows to RapidPro flows

The process for currently mapping flows and questions within EUMS to their corresponding RapidPro flow and action ids is cumbersome, to say the least. Please talk to a core developer in order to accomplish this mapping task in the short term. Note that the core team is working on making this more seamless before the end of EUMS phase 2, and will document proper steps for doing this mapping at that appropriate time.

## A Note on importing in users

For setting users within the EUMS system, there is currently no simple, automated way to get a bulk set of users into the system. For now, use the web application's admin page to enter in users one by one. Note that you can initially log in with the superuser created in the steps above.

## Troubleshooting

Elastic Search is necessary for some of the report pages to function properly. If you find it is not running properly on the production server, this could be because it did not get re-indexed properly on the deploy. To fix this, ssh into the Docker container and follow these steps:

```
cd /opt/app/eums
source ~/.virtualenvs/eums/bin/activate
python manage.py shell_plus < eums/elasticsearch/run_sync.py
```
