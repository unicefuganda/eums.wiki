# Setup
## Prerequisites
In order to run EUMS, you'll need the following prerequisites installed on your server:
* Chef 11.8.2

You will also need to add your public ssh key to the .ssh/authorized_keys file in the home directory of the user you will be using to deploy on the server you are deploying to.


#NOTE: THE FOLLOWING STEPS SHOULD BE RUN ON THE HOST YOU ARE USING TO DEPLOY AND NOT ON THE SERVER YOU ARE DEPLOYING TO.

## Clone the EUMS repository
```
$ git clone https://github.com/unicefuganda/eums.git
$ cd eums
```

## Setup a MailGun account
[Mailgun](http://www.mailgun.com/) is used for sending and tracking emails within the system. Visit [this](http://www.mailgun.com/) URL and create an account. Get the account API key which you will use in the following steps.

## Setup a RapidPro account
[RapidPro](https://rapidpro.io) is used as text messaging service to run surveys in the form of text messages. Create a RapidPro account and get the account API key which you will use in the provisioning step.

## Create the provisioning parameters file.
You will need to create a text file with the following provisioning parameters. 
* **USER** - This is the username of the user you need to login as on the server you are deploying to. This user should be able to run the sudo command without requiring a password.
* **KEY_LOCATION** - This is the location of the private key that you will need for ssh access to the server you are deploying to. For example /Users/me/.ssh/my_private_key_to_the_instance
* **HOST_IP** - This is the IP of the server you are deploying to.
* **RAPIDPRO_API_TOKEN** - This is the RapidPro API key that you should have gotten in a previous step.
* **MAILGUN_ACCESS_KEY** - This is the Mailgun API key that you should have gotten in a previous step.

No comments are allowed in this file. See [scripts/sample-provisioning-params.txt](https://github.com/unicefuganda/eums/blob/master/scripts/sample-provisioning-params.txt) for a sample provisioning file.

## Run the installation script for EUMS
```
$ ./scripts/staging.sh /path/to/your/provisioning-params.txt
```

#### Notes:
- Use the API token for the RapidPro instance you want to connect the instance you are provisioning to.
- Not specifying the RapidPro token will cause provisioning not to replace your settings. This is useful when you are re-provisioning an instance.
- This script will setup the appropriate database schema for the EUMS instance. In addition, it will populate many of the tables with reference data, including adding one user with superuser privileges.
- This script will NOT populate the Consignees and Programme tables, nor the Contacts and Users table (outside of the one superuser). Please see below on instructions for populating these tables with an initial set of data.

## Importing data for Consignees, Programmes, and Users

**Note:** For importing in Contacts, see below under the setup for the Contacts service.

For Consignees and Programmes, use the postgres pgAdmin utility in order to do the import. This will require the data to be within a CSV file, without headers.

* For Consignees, the CSV rows would include NAME, CUSTOMER_ID, and TYPE.
    * NAME: Name of the consignee, as listed in Vision.
    * CUSTOMER ID: Customer id, which also comes from Vision.
    * TYPE: 'implementing partner' can be entered as a default for all rows.
    * e.g. 'John Smith', '22', 'implementing partner'

* For Programmes, the CSV rows would include NAME and WB_ELEMENT_EX.
    * NAME: Name of the programme, as it comes from Vision.
    * WBS_ELEMENT_EX: Also as is listed in Vision.

* For Users, there is no current simple, automated way to get a bulk set of users into the system. For now, use the web application's admin page to enter in users one by one.

## Set up the Contacts service
Follow the deployment instructions [here](https://github.com/unicefuganda/contacts) in order to get the contacts service up and running, as well as populating the contacts collection with an initial set of contacts. 

# Configuration
## Configure the RapidPro account
The provisioning process creates flows and questions based on flow ids and node ids in the default End User and EUMS IP & Sub-consignees flows in the **UNICEF Uganda** RapidPro account. To configure EUMS to work with a different account, follow the following steps:

1. Import the default End User and EUMS IP & Sub-consignee flows from [here](https://github.com/unicefuganda/eums/blob/master/eums/fixtures/eums-end-user.json) and [here](https://github.com/unicefuganda/eums/blob/master/eums/fixtures/eums-ip-sub-consignees.json) respectively.

2. Map the ids of the flows and the questions in your new EUMS instance's database to the flow ids and the node uuids in the new RapidPro account. If this is not done, your new EUMS instance will not be able to start flows and/or receive messages from end users. To do this, add your mapping to the rapid-pro-id-translation.txt file found [here](https://github.com/unicefuganda/eums/blob/master/scripts/rapid-pro-id-translation-file.txt) and then run the following script on the server.
```
$ cd /home/eums/app/scripts
$ ../manage.py runscript translate_rapid_pro_ids
```

##Configure the dashboard map

You can find the steps for configuring the map for a specific country [here](https://github.com/unicefuganda/eums/blob/master/settingup-eums-maps.md).

[[VISION import guide|VISION-Import-Guide]]
