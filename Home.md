# Applicability of data distribution technologies within ITS_

Welcome to our development wiki page. Information on this site is used for sharing inputs from participants. The presentation follows the general outline that the WG adopted, but the information contained herein is raw and has not been reviewed. This site is intended to be used as an easy way to share the initial drafts of ideas for the document but does not reflect the consensus of the WG.

# Introduction (Executive Summary)
# Scope
# Normative references
# Terms and definitions
# Symbols and abbreviations
# Transitioning from traditional to cooperative thinking
## General
Over the last several years, appreciation has grown for the fact that some of the information acquired and exchanged between entities when implementing a specific ITS service has potential value outside that service domain.  The challenges inherent in attempting to address this issue are two-fold.  First, information has value and often those involved in the acquisition attempt to retain ownership of and control over such information.  Secondly, assuming the information could be made available from the source, the technical challenge of getting the information to the right places at the right times arises.  In this technical report, the later issue is addressed, leaving the former to regulatory entities and other stakeholders in the ITS community.

## Traditional view (DR)
In the traditional view of implementing an ITS service, the relevant stakeholders including service providers and system integrators, agree on what is now referred to as a “Concept of Operations”, or ConOps.  This involves describing in detail the service (the “why”), the actors participating in the service (the “who”), the requirements on information that must be generated and exchanged by entities engaged in the service (the “what”), and the means by which the service will be implemented (the “how”) which more often than not involves specifying the details of how the information is to be encoded and transferred between the entities.  The result is a “silo” in which only certain stakeholders are allowed to “enter”, and out of which data only flows with stakeholders permission. 

A simple example serves to illustrate this process.   Local transportation authorities that manage all the traffic flow in a given region a while ago got together and decided that having loop detectors at intersections would allow a significant improvement in traffic management/flow by using information about detected vehicles in the vicinity to control signalling at intersections.  Together with system engineers and integrators, a system was specified, designed and deployed (using loop detectors, communication links and a centralized processing platform) that collected data from the loop detectors, sent that information to a central site for processing from which signal phase and timing commands were issued throughout the network of signal controllers.  The loop detector outputs and the commands that control the signal controllers are under the control of the service provider which in this case is the local road authority.

A key technical characteristic of such “hub and spoke” silo implementations is that the systems critically depend on the performance of a small subset of the infrastructure deployed, generally the central processing system or systems through which all the information flows.  In addition to the unfortunate property that the information is generated and remains in a silo, such systems have “single points of failure”, and equally important is the fact that they do not “scale” well generally.  As the number of spokes increases, the load on the central systems exceeds their capabilities and the service degrades or fails completely.
### Should include views from HARTS (www.htg7.org)


## Cooperative view
Should include a view developed by Mark Carrier
 More recently, service providers and system integrators have been realizing that implementing services in silos has the very unfortunate consequence of an increased complexity and cost of implementation over that which could be achieved by cooperating and sharing information across service domains. Implementation of N GPS and wireless communication modules to implement N ITS services that require vehicle location simply does not make economic or practical sense.  Implementation of a silo emergency call service (e.g. eCall) that uses a cellular modem makes no sense in a system where similar cellular modems are deployed for a variety of other services such a route planning and guidance. Similarly, the sending of information (e.g. “probe data”) multiple times over the same communication interface to different entities to implement a number of different services that need the same information is inefficient and costly.   The challenge these service providers and system integrators face is how to overcome these inefficiencies for the benefit of each other.  They need to learn to cooperate!

Cooperation involves two things: 1) the desire to do so which means the releasing of information to and the requesting of information from stakeholders and systems in other service domains, and 2) implementation of means for doing so in a scalable manner, safely and securely, taking into account all necessary privacy and anonymity concerns regarding the information to be exchanged.  Only the latter is addressed in this technical report.  

Given that the concept of implementing services in silos is the source of the problem, obviously, that concept should be abandoned.  To paraphrase a famous Einstein quote: “One can not solve a problem with the same thinking that created it!” Over the last two decades, a significant amount of technology has been developed based on three fundamental principles: 1) abstraction of applications (which implement services) from the underlying means of communication, 2) the “hub-and-spoke” model of implementing services does not scale and is not cooperative (it’s hard to share information) and needs to be replaced with a distributed model in which the focus is on getting information where it needs to go when it needs to be there, and 3) centralized computing is giving way to edge/fog computing as the Internet of Things (of which all of ITS is a part!) starts to become a reality. 

The first of these principles is embodied in the CALM set of standards developed by TC204 WG16 over the last two decades.  The second of these principles is embodied in the various data distribution technologies that have been developed, standardized and deployed over the last two decades, and the third of these principles is undergoing a similar development path at the present time.  The changes are the essential ingredients in implementing ITS in a manner in which the focus is on sharing of information between services and optimization of the value of that information.  The change is from a peer-to-peer communication oriented thinking where applications communicate amongst themselves, to data-centric thinking where applications interact with data, not other applications.    

## Summary of needs
# Technologies considered 
Text for this section has been based on “Industrial Internet of Things Volume G5; Connectivity Framework”


## Approach
There are a significant number of information exchanges with most combinations of flow characteristics. This suggests that first and foremost, any data distribution technology should be flexible in its ability to satisfy these requirements. There are a few individual requirements that, since they appear relatively infrequently, would not seem to be as critical:

- Ultralow latency
- Reversible pseudonymity

Secondly, any flow that is by nature a transactional data exchange is likely better suited to a client-server transaction-based information exchange rather than any sort of publish-subscribe. Most of those types of information flows are low bandwidth, tend toward higher confidentiality and integrity requirements. Removing those from the list of information flows does not demonstrably change the analysis, however. Any chosen DDS technology should be able to support all variations of the strawman technical requirements noted above.
In addition, we should ask a few other questions about the technology. 

- How mature is it? 
- On what platforms is it available? 
- How many suppliers on each platform?
- Does it require a separate registration/discovery service for data and providers? If yes, how does the architecture of that service impact deployment? If yes, does the registration service allow subscription by meta-data including time start/stop, geographic location, type of source?
- Does it require any particular lower layer protocols?
- Does it support IP-multicast?
- Does it work with existing ITS security mechanisms, including requirements for crypto-operations to be performed in an HSM?
- Are there any independent performance-based analyses available that demonstrate the performance, scalability, installation and maintenance challenges related to using this technology?
- What impacts does this technology have on other services operating on the device on which it is installed? 
This last question may be the most impactful. What kinds of impacts might there be? Technology updates, installation procedures, licensing requirements and resource consumption are all possible. 

### Architectural Topology 
Lastly, we should note that there are two basic architectural mechanisms for publish-subscribe architectures, and these use resources in different ways:

1. Source-as-publisher: the source device is both data source and data publisher. This implies requirements on the device: it must manage subscriptions and it must provide the physical communications mechanism for satisfying subscriptions. This suggests a peer-to-peer relationship between all participants; however, since a subscriber may be a publisher, a client-server model may be constructed if data sources limit subscriptions. 
![Source as Publisher](../raw/master/draft_content/SourceAsPub.png)

2. 2.	Source-as-provider: the source device is data source only. This requires another device to serve as a publisher and that the source device has a physical communications mechanism that can reach the publisher. 
![Source as Provider](../raw/master/draft_content/SourceAsProvider.png)

It is likely that both of these models will be advantageous for different types of information flow triples. Ideally, both approaches are viable and the decision on which approach to use will depend on the type of data provided and its intended use. While a given standard may support both peer-to-peer and client-server architectures as described under (1) above, it is likely that any compliant implementation of (1) is significantly more complex than an implementation of (2), suggesting that if nothing else, approach (2) suggests a smaller footprint on data sources.
Additionally, the publish-subscribe architecture may affect, and be affected by, the network topology over which communicating systems are deployed
Might we define criteria that help us determine this?

- Impact of the publication on resources can be considered constrained by the availability of bandwidth and other resources necessary to satisfy the publication
- What are the characteristics of data that suggest it would be a better candidate for one approach versus the other?
- What are the anticipated characteristics of data usage that suggest on approach versus another?

### Summary of Criteria
Architectural Topology
Maturity (Document link)
Known Deployments
Platform Availability
Suppliers (number, size, maturity)
Registration and Discovery Support
Protocol Dependencies
Multicast Support
Support for ITS Security Mechanisms
Support for other Security Mechanisms
Performance-based Analysis Reference
Device Deployment Impacts
Impact on Network Topology
Suitability to Particular Types of Information Exchange
Desireable, Undesirable Usage Scenarios


## AMQP
|Characteristic|Value|
|------------|------------|
|Architectural Topology	|     |
|Maturity (Document link)| Developed by the OASIS open standards consortium, Version 1.0 published in 2014 as ISO/IEC 19464.|
|Known Deployments | Microsoft Windows Azure Service Bus, IBM Mqlight, JPMorgan, Red Hat’s Cloud services |
|Platform Availability | AMQP exists as a plugin to JMS, and so is available on any platform with a Java Runtime Engine. |
|Suppliers (number, size, maturity) | There are numerous commercial implementations. Apache, IIT Software, JORAM. |
|Registration and Discovery Support | |
|Protocol Dependencies | |
|Multicast Support | |
|Support for ITS Security Mechanisms | |
|Support for other Security Mechanisms | |
|Performance-based Analysis Reference | |
|Device Deployment Impacts | |
|Impact on Network Topology | |
|Suitability to Particular Types of Information Exchange	 | |
|Desireable, Undesirable Usage Scenarios | |

## Apache Kafka
## ISO 17429
## MQTT
| Characteristic | Value |
|----------------|-------|
|Architectural Topology	|MQTT is designed to be a lightweight, simple, publish/subscribe message delivery protocol imposing as little performance impact on clients as possible. As such it uses a Hub and Spoke design with the ‘Hub’ responsible for client subscription tracking and message distribution.<br/><br/>Its primary use case appears to be in “The Internet of Things”, a platform where multiple low power devices and sensors collect and share information toward multiple goals and objectives.<br/><br/>The architecture could be shaped to support the geographical and jurisdictional boundaries of Road/Transport Authorities. Acknowledgement and support of jurisdictional boundaries is an important architectural characteristic toward acceptance and adoption.|
|Maturity (Document link)|MQTT was created in 1999 by two engineers — Andy Stanford-Clark (IBM) and Arlen Nipper (Eurotech). MQTT Version 3.1.1 was made an OASIS standard in 2014, and appears in ISO under ISO/IEC 20922:2016.|
|Known Deployments|Microsoft Azure IoT hub, Amazon IoT, Google Cloud IoT Core, IBM IoT Connected Vehicle Insights. Samsung’s ARTIK Cloud and many more.<br/><br/>50 Million+ device case study using AWS’s IoT platform - https://c3iot.ai/customers/enel-largest-production-deployment/<br/><br/>IECC Scalable (Rail signal controller platform, Edinburgh) – https://www.globalrailwayreview.com/news/19415/deltarail-completes-pioneering-edinburgh-signalling-control-installation/<br/><br/>The US Department of Homeland Security’s Next Generation First Responder Apex Program - https://www.dhs.gov/sites/default/files/publications/998_NGFR-Integration-Handbook_Version-3.0_Part02_180621-508.pdf<br/><br/>Appears as a distribution mechanism for GeoTile information under the C-MOBILE project - D3.3 Low-level implementation ready architecture  (Section 4.2.6.1)|
|Platform Availability|MQTT has opensource implementations such as Eclipse Mosquitto, has a number of proprietary ‘enterprise platforms’ such as HiveMQ, it is also available on the major IoT cloud platforms in various forms, see Known Deployments above.|
|Suppliers (number, size, maturity)|Supported by multiple suppliers depending on deployment, including:<br/>CISCO<br/>IBM<br/>Microsoft<br/>Amazon<br/>Google<br/>…|
|Registration and Discovery Support|The protocol requires participating clients to be preconfigured with the broker’s (the hub in the hub n’ spoke design) connection details.|
|Protocol Dependencies|TCP (or UDP in the case of MQTT-SN)|
|Multicast Support|No support for multicast.|
|Support for ITS Security Mechanisms|As the protocol offers an open framework for message communications, the protocol is able to deliver any message, including signed ETSI, ISO or IEEE C-ITS messages.|
|Support for other Security Mechanisms|Uses SSL/TLS where confidentiality is required. Allows publishing and subscribing to be restricted where required.|
|Performance-based Analysis Reference|http://www.scalagent.com/IMG/pdf/Benchmark_MQTT_servers-v1-1.pdf|
|Device Deployment Impacts|Impact dependent on client implementation, however, designed for devices with limited resources (IoT).|
|Impact on Network Topology|Introduces peer-broker-peer network communications. Does not preclude co-existence with peer-to-peer short-range radio communications.|
|Suitability to Particular Types of Informaiton Exchange|Suitable for small, fast message exchanges. (Although a single MQTT payload can be in excess of 500MB)|
|Desireable, Undesirable Usage Scenarios|• IoT communications to/from C-ITS equipment<br/>•	Transport jurisdiction communications (such as road hazard information) to/from C-ITS equipment<br/>•	Transport jurisdiction station configuration, such as legislated radio frequency, or mandated application/use case installation or parameterisation.<br/>• GeoTiling<br/>• Service announcements<br/>• Allows for Jurisdictional handovers to occur by changing brokers<br/>• Open data payload and on-the-fly topic creation enables new applications and data schemas without redesign.<br/>• Undesirable for peer-peer communication scenarios|

## Null
## OMG DDS
## SNMP
Not a publish-subscribe technology, but a high-level protocol used to change or retrieve data.

| Characteristic | Value |
|----------------|-------|
|Architectural Topology	| Point-to-Point|
|Maturity (Document link)|Extremely mature. The most modern version is SNMPv3, defined in IETF RFC 3411-3418|
|Known Deployments|Cisco IOS; earlier versions dominate the network device market|
|Platform Availability|Available on a wide variety of platforms off the shelf|
|Suppliers (number, size, maturity)|Available on a wide variety of platforms off the shelf|
|Registration and Discovery Support|Defines data in a Management Information Base(MIB). The effort to define this data |is similar to many other formats. Both the information requestor and data provider must have the same information for the relevant item.|
|Protocol Dependencies|TCP/IP or UDP/IP|
|Multicast Support||
|Support for ITS Security Mechanisms|SNMPv1 can operate over TLS, though this is secure only if TLS is terminated inside the device. Any version of SNMP should operate over a secure session as proposed in ISO 21177|
|Support for other Security Mechanisms|SNMPv3 provides encryption (using MD5 or DES), integrity protection and message authentication (using MD5, SHA and keyed algorithms) natively|
|Performance-based Analysis Reference||
|Device Deployment Impacts||
|Impact on Network Topology||
|Suitability to Particular Types of Informaiton Exchange||
|Desireable, Undesireable Usage Scenarios||


See “SNMP_Analysis.docx” as input
## SOAP
## WebSub
## Technology n+1 (i.e., additional technologies identified)
## Summary
# Recommendations/Findings
# Annex A Example applications of technologies  (MB to start on)
## General
## AMQP
## Apache Kafka
## ISO 17429
## MQTT
## Null
## OMG DDS  
## SNMP
## SOAP
## WebSub