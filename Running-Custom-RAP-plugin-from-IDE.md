Running RAP plugin from IDE is convenient during development and testing.

This document is explaining procedure for [RapPluginExample](https://github.com/symbiote-h2020/RapPluginExample) but you need to configure it.

In order to run RapPluginExample from your IDE you need to do following:

### 1. Tunnelling ports

**ATTENTION:** If you use docker directly (not using docker-machine) and docker is in the same machine as IDE then you can skip this step

- You need to tunnel port from virtual machine (in docker-machine) to local computer.
  - ports 5671 and 5672 for symbiote-rabbitmq - needed for every RAP plugin
  - port 8888 for symbiote-cloudconfig - needed for fetching configuration
  - port 8001 for symbiote-rh - needed for RapPluginEaxample. It is used for registering resources
  - port 8080 for symbiote-aam - not needed for RapPluginExample - can be used for creating new platform user
  - if you want to expose other ports then you need to change `.yml` files for port mapping and also here tunnelling

- For Linux/Unix/Mac OSX run following commands each in different terminal:

```sh
docker-machine ssh default -L 0.0.0.0:5671:127.0.0.1:5671 -L 0.0.0.0:5672:127.0.0.1:5672 -L 0.0.0.0:8888:127.0.0.1:8888
```

- For Windows use [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) tool. [Here](https://websistent.com/how-to-use-putty-to-create-a-ssh-tunnel/) are instructions for port forwarding (mapping). 
  - E.g. for port 5671 configure putty like this:
    - Source port: 5671
    - Destination: 127.0.0.1:5671

#### Docker on remote machine

Besides previous steps you need to forward ports from your local machine to remote machine. You will do that by following instructions:

- For Linux/Unix/Mac OSX - run command in separate terminals:

```sh
ssh -L 5671:127.0.0.1:5671 -L 5672:127.0.0.1:5672 -L 8888:127.0.0.1:8888 user-name@remote-host
```

- For Windows - use Putty and make port forwarding
  - e.g. for port 5671 configure putty like this:
    - Source port: 5671
    - Destination: remote-host:5671

### 2. Create properties file for running in IDE 
Create property file `CloudConfigProperties/RapPluginExample-localhost.properties` with following content:

```
logging.level.eu.h2020.symbiote=DEBUG
rabbit.replyTimeout=60000
enablerLogic.registrationHandlerUrl=http://127.0.0.1:8001
spring.rabbitmq.host=127.0.0.1
```
  - If your RAP plugin name is different change the name of the file

### 3. Create file `docker-compose-swarm-custom-local.yml` 
Copy file `docker-compose-swarm-custom.yml` to `docker-compose-swarm-custom-local.yml` and in new file add in appropriate place following:
```
...
services:
  symbiote-cloudconfig:
    secrets:
      - source: rapplugindevconfig
        target: /home/CloudConfigProperties/RapPluginExample-localhost.properties
...
secrets:
  rapplugindevconfig:
    file: ./CloudConfigProperties/RapPluginExample-localhost.properties
...
```

- Modify content of the file according to the name of the file in the step 2.

### 4. Running swarm stack
Instead of command for running stack now you need to use following command:

```sh
docker stack deploy -c docker-compose-swarm-L1.yml -c docker-compose-ngrok-swarm-L1.yml -c docker-compose-swarm-custom-local.yml symbiote-app
```

  - Checking that configuration is OK
    - Look in log to see message similar to `Started EnablerConfigServiceApplication in 59.881 seconds (JVM running for 73.967)`
      
      run similar to this to see logs `docker logs symbiote-enabler_symbiote-rpe.1.gp6sd79jss7yj1e48ug4ji297 -f`

    - send request to config server by running `curl http://127.0.0.1:8888/RapPluginExample/localhost | json_pp | grep spring.rabbitmq.host` or by using Postman to send HTTP GET to the same URL and find line with:

      Line: `spring.rabbitmq.host" : "127.0.0.1",`

      This means that Rabbit is configured at 127.0.0.1 as expected.
        - Change the URL to the name of custom RAP plugin name if you have different name set in step 2

### 5. Creating Properties in Rap plugin project

- In the root of the project create file `bootstrap.proparties` with following content:

```
spring.application.name=RapPluginExample
spring.cloud.config.uri=http://127.0.0.1:8888
spring.profiles.active=localhost
```

- Change `RapPluginExample` to the name of your custom RAP plugin name if you have change it in step 2.

### 6. Running RAP plugin in IDE

Run class with `main` method. In our example it is `eu.h2020.symbiote.rappluginexample. RapPluginExampleApplication`.