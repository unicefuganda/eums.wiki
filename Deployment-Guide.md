# Setup
## Prerequisites
In order to run EUMS, you'll need the following prerequisites installed on your server:
* PostgreSQL 9.3 or above. Follow the instructions at [this](http://www.postgresql.org/download/) link for your particular server OS to get this properly setup.
* Chef 11.8.2
* Node
* 

## Create postgres user for PostgreSQL
`$ createuser -s -r postgres`

## Clone the EUMS repository
```
$ git clone https://github.com/unicefuganda/eums.git
$ cd eums
```

## Setup a MailGun account
[Mailgun](http://www.mailgun.com/) is used for sending and tracking emails within the system. Visit [this](http://www.mailgun.com/) URL and create an account. Get the account API key which you will use in the following steps.

## Create the provisioning parameters file.
You will need to create a text file with the following provisioning parameters. 

* USER=user
* KEY_LOCATION=/Users/me/.ssh/my_private_key_to_the_instance
* HOST_IP=10.10.10.10
* RAPIDPRO_API_TOKEN=RapidProToken
* MAILGUN_ACCESS_KEY=mailgunToken

No comments are allowed in this file. See [scripts/sample-provisioning-params.txt](https://github.com/unicefuganda/eums/blob/master/scripts/sample-provisioning-params.txt) for a sample provisioning file.

## Run the installation script for EUMS
```
$ ./scripts/staging.sh /path/to/your/provisioning-params.txt

# Notes:
 - Use the API token for the RapidPro instance you want to connect the instance you are provisioning to.
 - Not specifying the RapidPro token will cause provisioning not to replace your settings. This is useful when you are re-provisioning an instance.
```

## Set up the contacts service
Follow the Deployment instructions at [this](https://github.com/unicefuganda/contacts) link to get the contacts service up and running.


# Configuration