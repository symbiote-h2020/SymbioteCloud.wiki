**IMPORTANT NOTE:** Due to changes in construction of payloads stored in database, migration of data from AAM _2.x_ to _3.x_ and then from _3.x_ to _4.x/5.x_ is required. Necessary script can be found in [here](https://github.com/symbiote-h2020/AuthenticationAuthorizationManager/tree/develop/migration_scripts) both for Core AAM and Platform AAM.
Depending on your release, you might need to run both scripts. More specifically:
* if you have ***1.x*** release of symbIoTe (i.e. 2.x release of AAM) you need to run both ***2.0_to_3.0.js*** and ***3.0_to_4.0.js***
* if you have ***2.x*** release of symbIoTe (i.e. 3.x release of AAM) you need to run only ***3.0_to_4.0.js***    

To run the script you can simply execute the following command:   
```mongo {mongo_host}:{mongo_port} {script.js}```   
 
e.g. 
`mongo localhost:27017 3.0_to_4.0.js`   