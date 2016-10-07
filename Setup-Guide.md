# EPICO REST API Setup Guide
## Creating a configuration profile

EPICO REST API is modular, as it is organized in domains. Each domain is defined by a configuration profile, which must have a section like this:

```ini
[epico-api]
name=BLUEPRINT Release 2016-08
release=2016-08
backend=EPICO
```

where `backend` parameter is the EPICO backend used to answer the queries. For `EPICO` backend, the configuration profile must also be based on the ones written for (EPICO data loading scripts)[https://github.com/inab/EPICO-data-loading-scripts/wiki/Data-Loading-Guide], as it has to contain a pointer to the used data model, as well as the connection parameters to the Elasticsearch database instance which contains the data.

If you are using the `epico-rest` user, and its home directory is in `/home/epico-rest`, all the configuration profiles must be placed in `/home/epico-rest/EPICO-REST-API/config`. These files must have a `.ini` extension, and those ones of the same backend must have a unique value for `release` parameter.

## Creating the deployment directory
Create an installation directory (for instance, /home/epico-rest/EPICO-REST-API), and copy at least next content there: