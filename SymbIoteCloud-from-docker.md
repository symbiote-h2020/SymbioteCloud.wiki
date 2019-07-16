<!-- TOC -->

- [Cloud Deployment](#cloud-deployment)
    - [1. Preparation steps](#1-preparation-steps)
            - [1.1. [Register user and configure your platform](https://github.com/symbiote-h2020/SymbioteCloud/wiki/1.1-Register-user-and-configure-platform-in-symbIoTe-Core).](#11-register-user-and-configure-your-platformhttpsgithubcomsymbiote-h2020symbiotecloudwiki11-register-user-and-configure-platform-in-symbiote-core)
            - [1.2. Install prerequisites:](#12-install-prerequisites)
            - [1.3. Create folder for your deployment](#13-create-folder-for-your-deployment)
                - [2. Configuring and starting components depending on your preferred deployment](#2-configuring-and-starting-components-depending-on-your-preferred-deployment)
    - [_**Important Note:**_](#_important-note_)
            - [2.1. _Production, without docker-machine (boot2docker)_](#21-_production-without-docker-machine-boot2docker_)
            - [2.2. _Production, with docker-machine (boot2docker)_](#22-_production-with-docker-machine-boot2docker_)
            - [2.3. _Hackathon, without docker-machine (boot2docker)_](#23-_hackathon-without-docker-machine-boot2docker_)
            - [2.4. _Hackathon, with docker-machine (boot2docker)_](#24-_hackathon-with-docker-machine-boot2docker_)
            - [2.5. [Manage resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.8-Manage-resources)](#25-manage-resourceshttpsgithubcomsymbiote-h2020symbiotecloudwiki28-manage-resources)
    - [3. [Test integrated resource](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3-Test-integrated-resource)](#3-test-integrated-resourcehttpsgithubcomsymbiote-h2020symbiotecloudwiki3-test-integrated-resource)
            - [3.1. [Security](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.1-Security)](#31-securityhttpsgithubcomsymbiote-h2020symbiotecloudwiki31-security)
            - [3.2. [Search for resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.2-Search-for-resources)](#32-search-for-resourceshttpsgithubcomsymbiote-h2020symbiotecloudwiki32-search-for-resources)
            - [3.3. [Obtaining resource access URL](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.3-Obtaining-resource-access-URL)](#33-obtaining-resource-access-urlhttpsgithubcomsymbiote-h2020symbiotecloudwiki33-obtaining-resource-access-url)
            - [3.4. [Accessing the resource and actuating and invoking service for default (dummy) resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.4-Accessing-the-resource-and-actuating-and-invoking-service-for-default-(dummy)-resources)](#34-accessing-the-resource-and-actuating-and-invoking-service-for-default-dummy-resourceshttpsgithubcomsymbiote-h2020symbiotecloudwiki34-accessing-the-resource-and-actuating-and-invoking-service-for-default-dummy-resources)
    - [4. [Creating RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4-Creating-RAP-plugin)](#4-creating-rap-pluginhttpsgithubcomsymbiote-h2020symbiotecloudwiki4-creating-rap-plugin)
            - [4.1. [Customizing internal RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.1-Customizing-internal-RAP-plugin)](#41-customizing-internal-rap-pluginhttpsgithubcomsymbiote-h2020symbiotecloudwiki41-customizing-internal-rap-plugin)
            - [4.2. [Using RAP plugin starter](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.2-Using-RAP-plugin-starter)](#42-using-rap-plugin-starterhttpsgithubcomsymbiote-h2020symbiotecloudwiki42-using-rap-plugin-starter)
            - [4.3. [Creating RAP plugin in other languages](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.3-Creating-RAP-plugin-in-other-languages)](#43-creating-rap-plugin-in-other-languageshttpsgithubcomsymbiote-h2020symbiotecloudwiki43-creating-rap-plugin-in-other-languages)
            - [4.4. Development environment](#44-development-environment)
            - [4.5. Deploying custom plugin](#45-deploying-custom-plugin)
    - [5. [Resource Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5-Resource-Description-Examples)](#5-resource-description-exampleshttpsgithubcomsymbiote-h2020symbiotecloudwiki5-resource-description-examples)
            - [5.1. [JSON Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.1-JSON-Description-Examples)](#51-json-description-exampleshttpsgithubcomsymbiote-h2020symbiotecloudwiki51-json-description-examples)
            - [5.2. [RDF Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.2-RDF-Description-Examples)](#52-rdf-description-exampleshttpsgithubcomsymbiote-h2020symbiotecloudwiki52-rdf-description-examples)

<!-- /TOC -->


## Cloud Deployment

This document explains how to run the symbIoTe cloud for L1/L2 integration depending on your needs. There are two ways to run docker:
   1. directly (on linux)
   2. docker-machine (previously boot2docker) - in virtual machine

This influences how to expose port in virtual machine to local machine. So, there are 2 ways to run ngrok and 2 ways to expose port in production environment.

### 1. Preparation steps

##### 1.1. [Register user and configure your platform](https://github.com/symbiote-h2020/SymbioteCloud/wiki/1.1-Register-user-and-configure-platform-in-symbIoTe-Core). 
When getting the platform configuration you have to enter the following options:    
* Compliance Level: L1 or L2 (depending on the compliance level desired)
* Deployment Type: Docker

##### 1.2. Install prerequisites: 
- docker (18.03.x), 
- docker-compose (1.21.x), 
- docker-machine (0.14.x),
- bash, 
- curl,
- wget
   
##### 1.3. Create folder for your deployment 
---
**IMPORTANT NOTE**

Starting from release _**3.1.0**_, there are 2 extra steps needed as noted below.

---

* `mkdir symbiote-cloud` 
* change to that directory (e.g. `cd symbiote-cloud`)
* _unzip_ the configuration files to the directory from the _.zip_ downloaded earlier 
* enter the CloudConfigProperties folder, make any changes (if) you want in the properties (e.g. rabbitMQ credentials) and commit the changes (_**Starting from release 3.1.0**_):
```
cd CloudConfigProperties
git commit -am "Platform configuration"
cd ..
```
* create a docker volume to hold the CloudConfigProperties. Replace the **_{docker stack name}_** (e.g. symbiote-app) in the command below with your selected docker stack name (_**Starting from release 3.1.0**_):
```
docker container run --rm -v $PWD/CloudConfigProperties:/source -v {docker stack name}_symbiote-vol-config:/home/CloudConfigProperties -w /source alpine cp -r . /home/CloudConfigProperties/
```
* copy the docker-compose files for the desired compliance level: 
  * [docker-compose-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-swarm-L1.yml) and [docker-compose-prod-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-prod-swarm-L1.yml) for L1 integration. Also, [docker-compose-ngrok-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-ngrok-swarm-L1.yml) to run ngrok.
  * [docker-compose-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-swarm-L2.yml) and [docker-compose-prod-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) for L2 integration. Also, [docker-compose-ngrok-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) to run ngrok.
* Uncomment and configure the proxy settings in the docker compose files for L1/L2 (docker-compose-swarm-L1.yml, docker-compose-swarm-L2.yml) if you are behind a proxy.
* example of implementation of ResourceAccessProxyPlugin: 
  * L1: [docker-compose-swarm-custom.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-swarm-custom.yml)
  * L2: [docker-compose-swarm-custom.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-swarm-custom.yml)
* In some YML files are parts that are configuring PROXY. If you use proxy it should be uncommented and changed according to your proxy server and if you do not use it please comment those parts by putting # in the beginning of line. Parameters related to proxy are: JAVA_HTTP_PROXY, JAVA_HTTPS_PROXY, JAVA_SOCKS_PROXY and JAVA_NON_PROXY_HOSTS.

###### 2. Configuring and starting components depending on your preferred deployment
Here is table with instructions based on preferred deployment:

| Environment  | docker directly (on linux) | docker-machine |
| --- | --- | --- |
| **production environment** | section 2.1 | section 2.2 |
| **hackathon environment (ngrok)** | section 2.3 | section 2.4 |

### _**Important Note:**_
The compose files have been configured to block incoming external traffic to components other than the _nginx_ when _**docker compose**_ is used. However, this is not possible when using _**docker swarm**_. Consequently, the Platform Owners need to block the incoming external traffic to components by using other means e.g. iptables in all the swarm nodes.

##### 2.1. _Production, without docker-machine (boot2docker)_
1. Obtain certificate as described in https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2111-obtaining-the-ssl-certificate
 
   * Create dir nginx-certificates    
    `$ mkdir nginx-certificates`

   * Copy certificates to nginx-certificates     
    `$ sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates/`     
    `$ sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates/`

     
2. Run `docker swarm init` if the node is not a swarm manager. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers.
3. Run:
   * `docker stack deploy -c docker-compose-swarm-L1.yml -c docker-compose-prod-swarm-L1.yml -c docker-compose-swarm-custom.yml symbiote-app` to deploy the application in L1 compliance or 
   * `docker stack deploy -c docker-compose-swarm-L2.yml -c docker-compose-prod-swarm-L2.yml -c docker-compose-swarm-custom.yml symbiote-app` for L2 compliance. 
You can change the name of the service stack (symbiote-app) to be used.

4. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   *  `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
5. Run `docker stack rm symbiote-app` to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed.
6. You can run `docker swarm leave --force` to leave the swarm.  
   
##### 2.2. _Production, with docker-machine (boot2docker)_     
1. Obtain certificate as described previously
2. The following command maps     
   * port 443 in default docker-machine (localhost:443) to
   * local computer at port 443 on all interfaces (0.0.0.0:443)     
    `docker-machine ssh default -L 0.0.0.0:443:localhost:443`
3. Run steps 2-6 as described previously in Section 2.1.

##### 2.3. _Hackathon, without docker-machine (boot2docker)_    
Before starting with hackathon environment you need to install ngrok (https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2121-ngrok).
1. Run `docker swarm init` if the node is not a swarm manager. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers.
2. Run 
   * `docker stack deploy -c docker-compose-swarm-L1.yml -c docker-compose-ngrok-swarm-L1.yml -c docker-compose-swarm-custom.yml symbiote-app` to deploy the application in L1 compliance or 
   * `docker stack deploy -c docker-compose-swarm-L2.yml -c docker-compose-ngrok-swarm-L2.yml -c docker-compose-swarm-custom.yml symbiote-app` for L2 compliance. 
3. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   * `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
4. Run `docker stack rm symbiote-app` to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed.

##### 2.4. _Hackathon, with docker-machine (boot2docker)_  
Before starting with hackathon environment you need to install ngrok (https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2121-ngrok).
1. Run `docker swarm init` if the node is not a swarm manager. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers.
2. Run `docker-machine ssh default -L 0.0.0.0:8102:localhost:8102` for mapping port in virtual machine to this computer.
3. Run
   * `docker stack deploy -c docker-compose-swarm-L1.yml -c docker-compose-ngrok-swarm-L1.yml -c docker-compose-swarm-custom.yml symbiote-app` to deploy the application in L1 compliance or 
   * `docker stack deploy -c docker-compose-swarm-L2.yml -c docker-compose-ngrok-swarm-L2.yml -c docker-compose-swarm-custom.yml symbiote-app` for L2 compliance. 
4. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   * `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
5. Run `docker stack rm symbiote-app` to stop the application and 
remove the service stack. Services, networks, and secrets associated 
with the stack will be removed.

##### 2.5. [Manage resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.8-Manage-resources)

### 3. [Test integrated resource](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3-Test-integrated-resource)
##### 3.1. [Security](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.1-Security)
##### 3.2. [Search for resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.2-Search-for-resources)
##### 3.3. [Obtaining resource access URL](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.3-Obtaining-resource-access-URL)
##### 3.4. [Accessing the resource and actuating and invoking service for default (dummy) resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.4-Accessing-the-resource-and-actuating-and-invoking-service-for-default-(dummy)-resources)

### 4. [Creating RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4-Creating-RAP-plugin)

##### 4.1. [Customizing internal RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.1-Customizing-internal-RAP-plugin)
##### 4.2. [Using RAP plugin starter](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.2-Using-RAP-plugin-starter)
##### 4.3. [Creating RAP plugin in other languages](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.3-Creating-RAP-plugin-in-other-languages)
##### 4.4. Development environment
During development and testing of RAP plugin it is convenient to run it in IDE on local machine. In that case follow steps in [this document](https://github.com/symbiote-h2020/SymbioteCloud/wiki/Running-Custom-RAP-plugin-from-IDE).
##### 4.5. Deploying custom plugin
When you are finished with your custom RAP plugin and you have tested it (explained in section 4.4). Then you need to deploy it in docker environment. You need to do following:
1. Create docker image from builded jar
2. Upload image to machine where is running docker implementation
  - you can export image to file, transfer file to machine with docker implementation and import image or
  - you can upload image to docker hub and use image from there
3. change docker-compose-swarm-custom.yml to use your image
4. restart docker swarm stack

### 5. [Resource Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5-Resource-Description-Examples)
##### 5.1. [JSON Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.1-JSON-Description-Examples)
##### 5.2. [RDF Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.2-RDF-Description-Examples)