This document explains how to run the symbIoTe cloud depending on your needs.

There are two ways to run docker:
   1. directly (on linux)
   2. docker-machine (previously boot2docker) - in virtual machine

This influences how to expose port in virtual machine to local machine. So there are 2 ways to run ngrok and 2 ways to expose port in production environment

Here are instructions for different ways of running them:


1. Preparation steps

    1.1. [Register user and configure your platform](https://github.com/symbiote-h2020/SymbioteCloud/wiki/1.1-Register-user-and-configure-platform-in-symbIoTe-Core). For hackathon environment you need to install [ngrok](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2121-ngrok) and get from there your platform url. When getting the platform configuration you have to enter the following options:    
    * Compliance Level: L1
    * Deployment Type: Docker

    1.2. Install prerequisites: docker (18.03.x), docker-compose (1.21.x), bash, curl

    1.3. Create folder for your deployment (e.g. `mkdir symbiote-cloud`), change to that directory (e.g. `cd symbiote-cloud`) and copy the docker-compose files and the from [here](https://github.com/symbiote-h2020/SymbioteCloud/tree/master/resources/docker/docker-compose/L1)

2. Configuring and starting components depending on your preferred deployment

    2.1. _Production, without docker-machine (boot2docker)_
      1. Obtain certificate as described in https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2111-obtaining-the-ssl-certificate

          * Create dir nginx-certificates    
           `$ mkdir nginx-certificates`

          * Copy certificates to nginx-certificates     
           `$ sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates`     
           `$ sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates`
      2. Run `/dockerCloud.sh start`
      3. You can run `./dockerCloud.sh wait {platform URL}` for waiting all components to start. When you run the command of previous step, there is description of how to check all running components.

    2.2. _Production, with docker-machine (boot2docker)_     
      1. Obtain certificate as described previously
      2. The following command maps     
          * port 443 in default docker-machine (localhost:443) to
          * local computer at port 443 on all interfaces (0.0.0.0:443)     
      `docker-machine ssh default -L 0.0.0.0:443:localhost:443`
      3. Run `/dockerCloud.sh start`
      4. You can run `./dockerCloud.sh wait {platform URL}` for waiting all components to start. When you run the command of previous step, there is description of how to check all running components.

   2.3. _Hackathon, without docker-machine (boot2docker)_    
      1. Run `/dockerCloud.sh start-ngrok`
      2. You can run `./dockerCloud.sh wait {platform URL}` for waiting all components to start. When you run the command of previous step, there is description of how to check all running components.

   2.4. _Hackathon, without docker-machine (boot2docker)_  
      1. Obtain certificate as described previously
      2. Execute `docker-machine ssh default -L 0.0.0.0:443:localhost:443` as described previously
      3. Run `/dockerCloud.sh start-ngrok`
      4. You can run `./dockerCloud.sh wait {platform URL}` for waiting all components to start. When you run the command of previous step, there is description of how to check all running components.

    2.5. [Manage resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.8-Manage-resources)

3. [Test integrated resource](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3-Test-integrated-resource)

    3.1. [Security](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.1-Security)

    3.2. [Search for resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.2-Search-for-resources)

    3.3. [Obtaining resource access URL](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.3-Obtaining-resource-access-URL)

    3.4. [Accessing the resource and actuating and invoking service for default (dummy) resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.4-Accessing-the-resource-and-actuating-and-invoking-service-for-default-(dummy)-resources)

4. [Creating RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4-Creating-RAP-plugin)

    4.1. [Customizing internal RAP plugin](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.1-Customizing-internal-RAP-plugin)

    4.2. [Using RAP plugin starter](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.2-Using-RAP-plugin-starter)

    4.3. [Creating RAP plugin in other languages](https://github.com/symbiote-h2020/SymbioteCloud/wiki/4.3-Creating-RAP-plugin-in-other-languages)

5. [Resource Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5-Resource-Description-Examples)

    5.1. [JSON Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.1-JSON-Description-Examples)

    5.2. [RDF Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.2-RDF-Description-Examples)