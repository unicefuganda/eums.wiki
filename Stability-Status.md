# Stability status

In addition to the EUMS application itself, there is also other services that need to be running in order for EUMS to be functioning properly. These services include:

* Contacts Service - maintains the contact information for the EUMS system
* ElasticSearch - a robust search process that provides quick access to data
* Celery - used for background processes that will run asynchronously (e.g. for kicking off a RapidPro flow for a contact)
* RapidPro - the messaging tool used to communicate with IPs, Subconsignees, and End Users.

1. Contacts Service: This is a separate small application that contains the contacts for the EUMS system. Due to how small this application is, the stability should be quite high. Before the end of Phase 2, there is a plan to have more monitoring in place, where if this service goes down, a simple notification will be sent out in order to allow an administrator to troubleshoot why the service is down and correct it accordingly. Note also that in the future, more messaging can be in place when a user tries to specify a contact to tell that user that there is an issue with the contacts service and they should contact the system administrator.

2. Elastic Search: We run a separate process for allowing report screens to respond quicker to a user request. Note that this is only used on a minimal amount of report screens at the moment (e.g. the Supply Efficient Report), but can be (and really should be) expanded to other report screens for future phases. ElasticSearch is a proven technology that has widespread use in many applications, so the stability should be sufficient for EUMS purposes. Just as with the Contacts Service, there will be basic monitoring in place by the end of phase 2 to notify administrators if this service is down for some reason.

* Showing what is currently working well and what is likely to improve in the future. 
* And how we work around with the current version as we wait for it to become more stable in the future.
* This should probably also include a guide to upgrading to another version

## Upgrading to a new version

Please refer to the deployment instructions on how to deploy a new version of the EUMS application. Note that you can ignore the 'one-time only' steps when upgrading to a new version as these are just for the first deployment of the EUMS application for a specific country.