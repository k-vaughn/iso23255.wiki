# ISO 23255 _Intelligent transport systems -- Architecture -- Applicability of data distribution technologies within ITS_

Welcome to our development wiki page. Information on this site is used for sharing background information and thoughts during development. It may be used as an easy way to share the initial drafts of ideas for the document, but does not necessarily reflect the final approved TR.

Current outline
# Introduction (Executive Summary)
# Scope
# Normative references
# Terms and definitions
# Symbols and abbreviations
# Transitioning from traditional to cooperative thinking
## General  (DR – 1 week)
Over the last several years, appreciation has grown for the fact that some of the information acquired and exchanged between entities when implementing a specific ITS service has potential value outside that service domain.  The challenges inherent in attempting to address this issue are two-fold.  First, information has value and often those involved in the acquisition attempt to retain ownership of and control over such information.  Secondly, assuming the information could be made available from the source, the technical challenge of getting the information to the right places at the right times arises.  In this technical report, the later issue is addressed, leaving the former to regulatory entities and other stakeholders in the ITS community.

## Traditional view (DR)
In the traditional view of implementing an ITS service, the relevant stakeholders including service providers and system integrators, agree on what s now referred to as a “Concept of Operations”, or ConOps.  This involves describing in detail the service (the “why”), the actors participating in the service (the “who”), the requirements on information that must be generated and exchanged by entities engaged in the service (the “what”), and the means by which the serve will be implemented (the “how”) which more often than not involves specifying the details of how the information is to be encoded and transferred between the entities.  The result is a “silo” in which only certain stakeholders are allowed to “enter”, and out of which data only flows with stakeholders permission. 

A simple example serves to illustrate this process.   Local transportation authorities that manage all the traffic flow in a given region a while ago got together and decided that having loop detectors at intersections would allow a significant improvement in traffic management/flow by using information about detected vehicles in the vicinity to control signaling at intersections.  Together with system engineers and integrators, a system was specified, designed and deployed (using loop detectors, communication links and a centralized processing platform) that collected data from the loop detectors, sent that information to a central site for processing from which signal phase and timing commands were issued throughout the network of signal controllers.  The loop detector outputs and the commands that control the signal controllers are under the control of the service provider which in this case is the local road authority.

A key technical characteristic of such “hub and spoke” silo implementations is that the systems critically depend on the performance of a small subset of the infrastructure deployed, generally the central processing system or systems through which all the information flows.  In addition to the unfortunate property that the information is generated and remains in a silo, such systems have “single points of failure”, and equally important is the fact that they do not “scale” well generally.  As the number of spokes increases, the load on the central systems exceeds their capabilities and the service degrades or fails completely.
### Should include views from HARTS (www.htg7.org)


## Cooperative view (DR)
Should include a view developed by Mark Carrier
 More recently, service providers and system integrators have been realizing that implementing services in silos has the very unfortunate consequence of an increased complexity and cost of implementation over that which could be achieved by cooperating and sharing information across service domains. Implementation of N GPS and wireless communication modules to implement N ITS services that require vehicle location simply does not make economic or practical sense.  Implementation of a silo emergency call service (e.g. eCall) that uses a cellular modem makes no sense in a system where similar cellular modems are deployed for a variety of other services such a route planning and guidance. Similarly, the sending of information (e.g. “probe data”) multiple times over the same communication interface to different entities to implement a number of different services that need the same information is inefficient and costly.   The challenge these service providers and system integrators face is how to overcome these inefficiencies for the benefit of each other.  They need to learn to cooperate!

Cooperation involves two things: 1) the desire to do so which means the releasing of information to and the requesting of information from stakeholders and systems in other service domains, and 2) implementation of means for doing so in a scalable manner, safely and securely, taking into account all necessary privacy and anonymity concerns regarding the information to be exchanged.  Only the latter is addressed in this technical report.  

Given that the concept of implementing services in silos is the source of the problem, obviously that concept should be abandoned.  To paraphrase a famous Einstein quote: “One can not solve a problem with the same thinking that created it!” Over the last two decades, a significant amount of technology has been developed based on three fundamental principles: 1) abstraction of applications (which implement services) from the underlying means of communication, 2) the “hub-and-spoke” model of implementing services does not scale and is not cooperative (it’s hard to share information) and needs to be replaced with a distributed model in which the focus is on getting information where it needs to go when it needs to be there, and 3) centralized computing is giving way to edge/fog computing as the Internet of Things (of which all of ITS is a part!) starts to become a reality. 

The first of these principles is embodied in the CALM set of standards developed by TC204 WG16 over the last two decades.  The second of these principles is embodied in the various data distribution technologies that have been developed, standardized and deployed over the last two decades, and the third of these principles is undergoing a similar development path at the present time.  The changes are the essential ingredients in implementing ITS in a manner in which the focus is on sharing of information between services and optimization of the value of that information.  The change is from a peer-to-peer communication oriented thinking where applications communicate amongst themselves, to data-centric thinking where applications interact with data, not other applications.    

## Summary of needs
# Technologies considered (Map technologies to characteristics - TL)
Text for this section likely to be based on “Industrial Internet of Things Volume G5; Connectivity Framework”
## Approach
## AMQP
## Apache Kafka
## ISO 17429
## MQTT 	(SAK)
## Null
## OMG DDS
## SNMP
See “SNMP_Analysis.docx” as input
## SOAP
## WebSub
## Technology n (perhaps other technologies identified in the reference reports)
## n+1 Summary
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