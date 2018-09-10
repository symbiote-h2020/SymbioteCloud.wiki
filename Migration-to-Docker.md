In this section, we describe the procedure that you need to follow in order to migrate to a _Docker deployment_ from a _manual_ one. As you imagine, the new Docker deployment will be completely _**clean**_. That means that the component databases will be empty. If that is fine with you, then before migrating please _delete all your registered resources from the current deployment_ and register them again once the docker deployment is online, in order to avoid any conflicts. In such a scenario, you only need to complete _**steps 1 and 2**_ described below. _Otherwise_, you need to perform a database migration to the new docker deployment. This is described in _**step 3**_:
1.  Follow the [instructions](https://github.com/symbiote-h2020/SymbioteCloud/wiki/Migration-to-3.0.0-from-earlier-releases) for migrating to the latest symbIoTe release (i.e. _3.0.0_)
2.  Deploy the latest symbIoTe release as described [here](https://github.com/symbiote-h2020/SymbioteCloud/wiki/SymbIoteCloud-from-docker).
3.  In case you want to perform a database migration, we provide some helpful scripts [here](https://github.com/symbiote-h2020/SymbioteCloud/tree/master/resources/docker/migration). First, you need to dump the symbIoTe databases from your current deployment. This can be done by executing the following command in the host of your current deployment.

```
./symbiote-mongo-dump.sh
```
This command will create a folder named _**mongo_backups**_ containing all the symbIoTe databases. Please, move this folder as well as the _**symbiote-mongo-restore.sh**_ to your docker host. If the host is the same machine, you can naturally omit this step. Then, on your docker host, once your docker deployment has been launched, you need to copy the necessary files on the mongo container and run the migration script. This can be done with the following commands:   
```
docker cp symbiote-mongo-restore.sh {mongo_container}:/home
docker cp mongo_backups/ {mongo_container}:/home
docker container exec -it {mongo_container} bash /home/symbiote-mongo-restore.sh
```
, where _**{mongo_container}**_ is the name of the symbIoTe mongo container which can be found by executing:
```
docker container ls
```
_Tab completion_ can also come in handy here for auto-completing the mongo container name.

**NOTE:**     
Since, by using the Docker deployment the PAAM will get a _new certificate_, some of the Platform clients might complain that the PAAM certificate is not valid. In such a scenario, simply _delete_ the keystore of the client and _re-deploy_ it.