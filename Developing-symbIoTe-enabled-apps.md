= Introduction =
This tutorial covers the development of symbIoTe-compliant apps. It provides hands-on examples for application developers showing how to query resources in the symbIoTe core, gathering information on sensors and finally retrieving data from specific sensors.

= Prerequisites =
This tutorial uses Python 3.6 as example, though the code given can easily be extended to other platforms as well. Please note that client libraries are available for Java developers at [TOBEINSERTED]

= API Endpoints =
While other symbIoTe core servers are available, this tutorial references the open server available at http://symbiote-open.man.poznan.pl. For the sake of readability, we subsequently reference this server as "symbIoTe core"

= Usecase =
In this tutorial, you will learn to:

* Perform authentication against symbIoTe core
* Perform queries for (public) resources on symbIoTe core
* Fetch data from this resource

= Authenticating against symbIoTe core =
The easiest way to perform authentication, is to acquire a guest security token from symbIoTe core and to build a so-called security header afterwards:

> import time
> import json
> import requests

> response     = requests.post("https://symbiote-open.man.poznan.pl/coreInterface/get_guest_token")
>
> x_auth_token = response.headers["x-auth-token"] 




