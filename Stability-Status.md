# Stability status

In addition to the EUMS application itself, there are other applications and processes that need to be running in order for EUMS to be functioning properly. These include:

* Contacts Service - maintains the contact information for the EUMS system
* ElasticSearch - a robust search process that provides quick access to data
* Celery - used for background processes that will run asynchronously (e.g. for kicking off a RapidPro flow for a contact)
* RapidPro - the messaging tool used to communicate with IPs, Subconsignees, and End Users


* Showing what is currently working well and what is likely to improve in the future. 
* And how we work around with the current version as we wait for it to become more stable in the future.
* This should probably also include a guide to upgrading to another version

## Upgrading to a new version

Please refer to the deployment instructions on how to deploy a new version of the EUMS application. Note that you can ignore the 'one-time only' steps when upgrading to a new version as these are just for the first deployment of the EUMS application for a specific country.