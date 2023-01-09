This page contains a copy of the definitions of all model elements according to the Plattform Industrie 4.0 CSS Whitepaper.

# Table of Contents
- [Capability](https://github.com/hsu-aut/css-ontology/wiki/definitions#Capability)
- [Property](https://github.com/hsu-aut/css-ontology/wiki/definitions#Property)
- [CapabilityConstraint](https://github.com/hsu-aut/css-ontology/wiki/definitions#CapabilityConstraint)
- [Service](https://github.com/hsu-aut/css-ontology/wiki/definitions#Service)
- [ServiceRequester](https://github.com/hsu-aut/css-ontology/wiki/definitions#ServiceRequester)
- [ServiceProvider](https://github.com/hsu-aut/css-ontology/wiki/definitions#ServiceProvider)
- [ServiceOffer](https://github.com/hsu-aut/css-ontology/wiki/definitions#ServiceOffer)
- [Skill](https://github.com/hsu-aut/css-ontology/wiki/definitions#Skill)
- [SkillInterface](https://github.com/hsu-aut/css-ontology/wiki/definitions#SkillInterface)
- [SkillParameter](https://github.com/hsu-aut/css-ontology/wiki/definitions#SkillParameter)
- [Process](https://github.com/hsu-aut/css-ontology/wiki/definitions#Process)
- [Resource](https://github.com/hsu-aut/css-ontology/wiki/definitions#Resource)
- [Product](https://github.com/hsu-aut/css-ontology/wiki/definitions#Product)

***

# Capability
Implementation-independent specification of a function in industrial production to achieve an effect in the physical or virtual world.

**Notes:**
- A capability can be restricted by constraints.
- A capability can be specified by capability properties.
- A capability can be realized by skills.


# Property
Quality or characteristic inherent in or ascribed to any CSS model element.

**Notes:**
- Properties may be used to describe and differentiate all kinds of PPR entities (i.e.,
products, process steps, resources)
- Capabilities, services and offers are specified by properties in order to detail their
description with regard to certain entities (e.g. products, process steps, resources)

_Adopted from IEC 61360-1:2017 (Properties)_

# CapabilityConstraint
Condition imposed on a capability that further details its applicability.

**Notes:**
- A capability constraint can be formulated as one of the following three constraint types:
  - A precondition, i.e., a condition that must hold before a function can be executed.
  - A postcondition, i.e., a condition that must hold after a function has been executed.
  - An invariant, i.e., a condition that must hold during the execution of a function.
- A capability constraint restricts the values of the properties associated with the respective capability.
- A capability constraint can involve one or more properties.

# Service
Description of the commercial aspects and means of provision of offered capabilities.

**Notes:**
- The term “service” should be understood in the sense of economics and shall not be confused with e.g., web services.
- The capabilities and means of provisions are specified by properties
- A service is demanded by service requesters and provided by a service provider
- A service is an input for an offer proposed by a service provider, which can be received and accepted by a service requester

# ServiceRequester
Demands services under particular commercial aspects by providing either a specification of services or a specification of product requirements.

# ServiceProvider
Provides services and can propose offers to ServiceRequesters.

# ServiceOffer
Proposal for a binding contract from the Service Provider to execute one or more particular services that a ServiceRequester can receive and accept.

**Notes:**
- A ServiceOffer should determine the commercial aspects of the service provision and may remain valid for a certain period of time.
- An Offer may consist of partial offers proposed by different service providers.

# Skill
Executable implementation of an encapsulated (automation) function specified by a capability.

**Notes:**
- A skill must have a skill interface
- One capability can be realized by more than one skill.
- A skill may have any number of SkillParameters.
- A skill’s behavior conforms to a state machine.
- A skill controls a process step

# SkillInterface
Access point to configure, control and monitor a skill.

**Notes:**
- A skill interface exposes interaction points to be used by other external systems (e.g. MES, other skills).
- A skill interface exposes the state machine of a skill so that skill states can be monitored and transitions triggered.
- A skill interface exposes the parameters of a skill so that they can be written and read.

# SkillParameter
Data unit to configure, control and monitor the execution of a skill.

**Notes:**
- Skill parameters might be used as in- /output parameters
- Skill parameters might be used as results
- Skill parameters might have a relation or be equivalent to capability properties
_Source: IEC 171-05-41_

**Examples:**
- Skill parameter that is equivalent to a capability property: color of product
  - Property value is required by service requester
  - Property specifies a provided capability and may be used in capability constraints
  - Property value is passed to a skill parameter
- Skill parameter that is indirectly determined from a capability property:
  - Property: product material
  - Skill parameter: feed rate
  - Property value is required by service requester
  - Property specifies a provided capability and may be used in capability constraints
  - Skill parameter value needs to be calculated from property value before passing it to a skill

# Process
Production-relevant activity at any level of granularity that might affect materials and is performed by resources

**Notes:**
- In general, a process can be decomposed into sub-processes or single activities.
- A process can require capabilities to express that any suitable resource used for performing this process needs to provide compatible capabilities.
- A process step relates to materials that constitute either input or output for the processing in this step.
_Source: Specialized from Process according to IEV 351-42-33 (https://www.electropedia.org/iev/iev.nsf/display?openform&ievref=351-42-33) so that a single activity may also be considered as a process._

**Examples:**
Process step range from a subprocess for e.g. putting a complex assembly together, down to a single activity, such as fixating a screw. Moreover, also logistics-related actions are examples of process steps, including the feeding of materials into a working unit, the storage of intermediate products in a buffer, or the transportation of materials in between different factory facilities. Furthermore, also setup actions are considered process steps, such as the preparation of a machining station with the right tool, the mounting of the right gripper to a robot, or the cleaning of the working area in a station.


# Resource
Entity capable of performing functions specified as capabilities and potentially implemented as skills. [compare definition of “Functional Unit”]

**Notes**
- A production resource may consist of hardware, software or both
- A production resource may only provide capabilities (i.e. when engineering a resource, for planning purposes) and may additionally provide skills for automatic execution of the specified function.
- A human becomes a Production Resource, if that person is able to perform a function specified as a capability.
_Sources: IEV 171-01-22_


# Product
Physical object being used as an input or created as an output of a production process.

**Notes:**
- The term Product may be used for objects in various states of manufacturing and may be seen as a generic term for raw materials, work in process and finished goods. Consumable supplies such as fuel, lubricants or cleaning agents may also be regarded as products. Furthermore, both purchased parts as well as parts manufactured in-house may be regarded as products.
- Besides the actual product, there can be additional artifacts related to that product that are created and used in different life cycle phases to specify the product.
  - 3D/CAD models
  - specifications
  - BOM
- A Service Requester may use these additional artifacts to formulate requirements against products.