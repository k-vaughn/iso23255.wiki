# ISO 23255 _Intelligent transport systems -- Architecture -- Applicability of data distribution technologies within ITS_

Welcome to our development wiki page. Information on this site is used for sharing background information and thoughts during development, not for actual proposed text.

## Meeting 1
_6 June 2018_

The group tentatively decided that the report should include an analysis of the following Facility Layers for distributing data:
1. Null (custom messages)
2. SOAP
3. SNMP
4. ISO 17429
5. MQTT
6. OMG DDS
7. Apache Kafka

The group agreed that the report should emphasize that it is not attempting to propose a one-size-fits-all solution for ITS data exchanges. Rather, the intent of the analysis is to determine if there are use cases where modern data distribution technologies might be a more appropriate solution than the traditional “hub-and-spoke” designs.

The group determined that we needed to identify specific use cases for the analysis. We decided that the work in Australia and within HARTS might assist us in identifying appropriate use cases and that the analysis should consider a range of uses including forward-looking examples such as integrating with IoT applications with up to a 10-year time horizon. We also concluded that the needs analysis should consider the bandwidth limitations of communication links, the processing power of devices, and other characteristics that vary within the overall ITS environment. Finally, the analysis should also explicitly address privacy issues and the ability of each Facility Layer service to provide the necessary services.

## Meeting 2
_20 June 2018_

The group agreed that each Facility Layer technology should also be characterized as to what patents might apply and how flexible it would be to customize into our environment (e.g., how complex would it be to add support for IEEE 1609.2 certificates?)

## Meeting 3
_3 July 2018_

The following use cases were proposed for analysis
**C-ITS**
Back of Queue
Advanced red-light warning
Road Hazard Warning
Co-operative cruise control
Co-operative Merge
Loading zone booking
**IoT**
Pre-emptive Road condition (ice sensors, flood sensors, etc.)
Follow me Lighting
House-to-Vehicle Handover
Parking lot vacancy
**AI**
Traffic flow management
Speed management

We agreed that we would evaluate each link type against a set of characteristics. Example triple types (i.e., triple being a information flow from a source to a destination) might include:
* Ultra-low latency short-range wireless
* Short-range wireless
* Centre-to-mobile
* Centre-to-centre

Example characteristics for each link might include:
* Latency
* Cardinality
* Bi-directionality
* Confidentiality
* Integrity
* Pseudonymity
* Unlinkability
* Non-repudiation
* Throughput
* Quality of service?

We would also provide example triples that would exemplify each triple type pattern.