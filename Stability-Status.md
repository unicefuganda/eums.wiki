# Stability status

In addition to the EUMS application itself, these are the other applications or processes that need to be running in order for EUMS to be functioning properly:

* **Contacts Service** - maintains the contact information for the EUMS system
* **ElasticSearch** - a robust search process that provides quick access to data
* **Celery** - used for handling asynchronous jobs in the background
* **RapidPro** - the core messaging tool used for end user communication


## Upgrading to a new version

Please refer to the deployment instructions on how to deploy a new version of the EUMS application. Note that you can ignore the 'one-time only' steps when upgrading to a new version as these are just for the first deployment of the EUMS application for a specific country.