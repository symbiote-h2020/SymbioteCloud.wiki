# Introduction
This tutorial covers the development of symbIoTe-compliant apps. It provides hands-on examples for application developers showing how to query resources in the symbIoTe core, gathering information on sensors and finally retrieving data from specific sensors.

# Prerequisites
This tutorial uses Python 3.6 as example, though the code given can easily be extended to other platforms as well. Please note that client libraries are available for Java developers at [TOBEINSERTED]

# API Endpoints
While other symbIoTe core servers are available, this tutorial references the open server available at http://symbiote-open.man.poznan.pl. For the sake of readability, we subsequently reference this server as "symbIoTe core". symbIoTe core is essentially a registry for available sensor data, where sensors are references as "resources" subsequently. Please note, that symbIoTe core does not store actual sensor data (e.g. temperature sensor readings) but only meta-data on the sensors itself. 

# Usecase
In this tutorial, you will learn to:

* Perform authentication against symbIoTe core
* Perform queries for (public) resources on symbIoTe core
* Fetch data from this resource using the reverse access proxy

# Authenticating against symbIoTe core
The easiest way to perform authentication, is to acquire a guest security token from symbIoTe core and to build a so-called security header afterwards. First we acquire the guest token, by placing a HTTP-POST request at following end-point:

_import time_

_import json_

_import requests_

_response     = requests.post("https://symbiote-open.man.poznan.pl/coreInterface/get_guest_token")_
_x_auth_token = response.headers["x-auth-token"] _

As you can see, the guest token can be retrieved from the HTTP response headers. Using this token we are now ready to build the full _HTTP security header_:

_x_auth = {_
  _"token" : x_auth_token,_
  _"authenticationChallenge":"",_
  _"clientCertificate":"",_
  _"clientCertificateSigningAAMCertificate":"",_
  _"foreignTokenIssuingAAMCertificate":""_
_}_

_security_header = {_
   _"x-auth-timestamp" : str(int(round(time.time()*1000))),_
   _"x-auth-size"      : "1",_
   _"x-auth-1"         : json.dumps(x_auth_1)_
_}_

We are now ready to perform queries for resources at symbIoTe core. 

# Preparing and executing a query

The endpoint for querying resources at symbIoTe core is https://symbiote-open.man.poznan.pl/coreInterface/query. It accepts a couple of HTTP GET parameters as query parameters:

* platform_id (String)
* platform_name (String)
* owner (String)
* name (String)
* id (String)
* description (String)
* location_name (String)
* location_lat (Double)
* location_long (Double)
* max_distance (Integer)
* observed_property (List of Strings)
* resource_type (String)
* should_rank (Boolean)

location_lat, location_long and max_distance provide end-users with the opportunity to search for resources geographically. should_rank is enabled by default and ranks the search results by a ranking score with the highest score representing the closest match to the query. 

In order to perform the query, the HTTP security headers created before, needs to be passed to the query:

> response = requests.get("https://symbiote-open.man.poznan.pl/coreInterface/query",headers=security_header)

symbIoTe core returns all resources matching the query in JSON format:

>{
> "resources" : [
>   {
>     "platformId"   : "test1Plat",
>     "platformName" : "Test 1 Plat",
>     "owner" : null,
>     "name"  : "Statonary1",
>     "id"    : "591ae23eb80b283c012fdf26",
>     "description" : "This is statonary 1",
>     "locationName" : "Any city",
>     "locationLatitude" : 25.864716,
>     "locationLongitute" : 5.349014,
>     "locationAltitude"  : 35,
>     "observedProperties" : ["temperature","humidity"],
>     "resourceType" : ["http://www.symbiote-h2020.eu/ontology/core#StationarySensor"],
>     "ranking" : 0.2
>   }
> ]
>}

# Accessing sensor data
As said earlier, symbIoTe core does not store any sensor data. These need to be retrieved a so-called reverse-access-proxy (RAP). The RAP URL can be acquired using following endpoint:

> import requests
>
> response = requests.get("https://symbiote-open.man.poznan.pl/coreInterface/resourceUrls?id=591ae23eb80b283c012fdf26",header=security_header)

As you can see, we retrieve the RAP URL using the official symbIoTe ID as returned by the query earlier. You can query several ids at once by separating them using a comma. This is what the response will look like:

> {
>   "body" : { "https://enviro5.ait.ac.at/symbiote/rap/Sensors('591ae23eb80b283c012fdf26')" },
>   "message" : 'Success !',
>   "serviceResponse" : 'eyJHbGciiOiJFUzI1NiJ9.e',
>   "status" : 200
> }

# Retrieving sensor readings

Now we are ready to actually retrieve the sensor values:

> import requests
>
> requests.get("https://enviro5.ait.ac.at/symbiote/rap/Sensors('591ae23eb80b283c012fdf26')",headers=security_headers)

The response will look like this:

[
  {
     "resourceId" : "591ae23eb80b283c012fdf26",
     "location"   : {
          "@c" : ".WS84Location",
     },
     ... TBD
  }
]

# Further readings

* https://github.com/symbiote-h2020/ - symbIoTe source code
* https://github.com/symbiote-h2020/symbioteFXClient - similar example in Java
* https://symbiotedemo.slack.com/  - online support 
