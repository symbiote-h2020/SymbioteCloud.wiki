This is a page containing a detailed description of the platform L2 integration process for the _**Release 2.+**_. As a result of the following steps you
will setup and run symbIoTe Cloud components for your platform. You will also register your platform symbIoTe Core offered by symbIoTe
project, which collects the metadata for all symbIoTe-enabled platforms. You will also be able to register and access resources in federations
which your platform participates to.

In order to run symbIoTe Cloud components you need to have public IP address with DNS entry. For testing purposes and Hackathons, we provide
instructions that use ngrok tool/service but this is not for production.

### 6.1 Preparation steps

The process for making your platform L2-compliant is actually very similar to making your platform L1-compliant. The main difference is that in L2,
there is a need for some extra components (i.e. FederationManager, SubscriptionManager, PlatformRegistry).

***Microservices***

| Component                                        | Supported Version | Exposed ports | Purpose                                                                                                                                                                                             |
|--------------------------------------------------|-------------------|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FederationManager (FM) | 3.x               | 8202 - HTTP   | This component is responsible for listening to federation events (i.e. federation created/deleted/updated) and informing the other cloud components.                                                                                            |
| SubscriptionManager (SM                       | 3.x               | 8128 - HTTP   | This component is responsible for notifying about resource registration/update/unregistration other interested platforms in federations where our platform participates. |
| PlatformRegistry (PR)                       | 3.x               | 8203 - HTTP   | This component is responsible for storing metadata about resources exposed in the federations our platform participates to. This component also offers an endpoint for searching for such resources.                                                                                 |
| TrustManager (TM)                       | 3.x               | 8204 - HTTP   | This component is responsible for calculating the platform and resource trust.                                                                                 |
| BarteringAndTrading (BT)                       | 3.x               | 8205 - HTTP   | This component is responsible for bartering support in federations.                                                                                |
| SLA Manager (SLAM)                       | 3.x               | 8200 - HTTP   | This component is responsible for verifying that the agreed SLA is met.                                                                                 |

So, the Platform Owner has to **complete the steps described in chapters 1 and 2** before going on installing the extra components