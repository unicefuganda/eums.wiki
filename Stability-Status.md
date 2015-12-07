## Basic monitoring

Before the end of Phase 2, basic monitoring will be put in place for all processes running under Supervisor. These include:

* The EUMS application (uWSGI)
* The EUMS main database (PostgreSQL)
* The Contacts application
* The Contacts database (MongoDB)
* The celery process
* The celery broker (Redis)
* The ElasticSearch process
* The web server (nginx)

When one of these applications or processes goes down, basic notifications will be sent to appropriate administrators for that EUMS instance. With the given Supervisor logs, an administrator can then diagnose the issue and fix accordingly. Note that by the end of Phase 2, we do not foresee this having to occur often, but when issues do come up, then this is the way to address them for now.

## Upgrading to a new version

Please refer to the [Deployment Guide](https://github.com/unicefuganda/eums/wiki/Deployment-Guide) on how to deploy a new version of the EUMS application. Note that you can ignore the 'one-time only' steps when upgrading to a new version as these are just for first-time deployment of the EUMS application for a specific country.