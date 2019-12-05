# 1. Database Migration 
Due to changes in construction of payloads stored in database, migration of data from AAM _2.x_ to _3.x_ and then from _3.x_ to _4.x/5.x_ is required. Necessary scripts can be found in [here](https://github.com/symbiote-h2020/AuthenticationAuthorizationManager/tree/develop/migration_scripts) both for Core AAM and Platform AAM.
Depending on your release, you might need to run both scripts. More specifically:
* if you have ***1.x*** release of symbIoTe (i.e. 2.x release of AAM) you need to run both ***2.0_to_3.0.js*** and ***3.0_to_4.0.js***
* if you have ***2.x*** release of symbIoTe (i.e. 3.x release of AAM) you need to run only ***3.0_to_4.0.js***    

First, please _**shut down your current deployment**_ to avoid any data corruption. Then, you can run the migration scripts by simply executing the following command:   
```mongo {mongo_host}:{mongo_port} {script.js}```   
 
e.g. 
`mongo 127.0.0.1:27017 3.0_to_4.0.js`   

**DISCLAIMER:** Regarding the platform migration scripts, all the accounts will be automatically set to ***ACTIVE*** 
with the ***serviceConsent*** set to **true**. This is not GDPR-compliant, but we recommend this approach for testing 
environments. For production, we recommend to run the ***core scripts*** on the platform side as well, and to require _email verification_ and _service consent request_ from the users registered in your PAAM.


# 2. Upgrading to the newest version 3.0.0
Starting from _**3.0.0**_ release, the _**preferred method of deploying the symbIoTe cloud framework**_ is by using [Docker](https://github.com/symbiote-h2020/SymbioteCloud/wiki/SymbIoteCloud-from-docker). If you want to migrate from a manual deployment to a docker deployment, you can follow this [guide](https://github.com/symbiote-h2020/SymbioteCloud/wiki/Migration-to-Docker).    

The previous approaches of _deploying from sources_ and _deploying from jars_ will not be actively supported. However, if you insist on using these approaches, you have to do the following:
* _Deploying from sources:_ You have to 
  * pull the latest master branches
  * re-compile and deploy
* _Deploying from jars:_ You have to update the correct version of the each component in the [symbioteCloud.sh](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/helpers/symbioteCloud.sh). The latest version can be found either in the Releases tab of the corresponding repository e.g. for Registration Handler it is [3.0.0](https://github.com/symbiote-h2020/RegistrationHandler/releases) or in [jitpack](https://jitpack.io/#symbiote-h2020/RegistrationHandler).

# 3. Reconfigure the platform
* Download again the configuration.zip from the [administration](https://github.com/symbiote-h2020/SymbioteCloud/wiki/1.1-Register-user-and-configure-platform-in-symbIoTe-Core#113-getting-all-configuration-files-in-one-zip-optional)
* Reload the nginx configuration using the latest configuration which you downloaded on the previous step