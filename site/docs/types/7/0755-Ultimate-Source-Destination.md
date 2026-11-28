<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0755 Ultimate Sources and Destinations

Describes relationships that show the ends of the lineage graph for an individual element. The aim is to capture knowledge about the length and ends of the lineage graph for a popular element so it can be quickly retrieved rather than needing to traverse the graph each time this information is requested.

![Example](0755-Ultimate-Source-Destination-example.svg)

These relationships can link [Assets](/types/0/0010-Base-Model/#asset), or [Ports](/types/2/0217-Ports) or [SchemaAttributes](/types/5/0505-Schema-Attributes) depending on the level of detail that is known.  There are no rules on which elements in the information supply chain are given ultimate source and/or ultimate destination relationships.  In the example above, they only appear on the data sources and not the processes.  This could be further reduced by only including those assets that are [critical data sources](/types/4/0422-Governed-Data-Classifications).    

![UML](0755-Ultimate-Source-Destination.svg)

## UltimateSource relationship

The *UltimateSource* relationship links a node in the lineage graph to its ultimate source - ie the node at the start of the lineage data flow.  Its attributes are:

* *label* - type of request.
* *description* - description of the request.
* *iscQualifiedName* - qualified name of the associated information supply chain.
* *derivation* - where did the lineage relationship come from?
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).
* *integrationStyle* - Mechanism to flow data and control along the segment.
* *protocol* - Name of the protocol used to connect to the endpoint.
* *frequency* - How frequently is this expected to run? e.g.real-time, hourly, daily, on batch completion?
* *dataExchanged* - A full explanation of what data flows and why.
* *oneWay* - Is the data flowing one-way or bidirectional?
* *hops* - The number of hops along the lineage graph to the ultimate source organized by type of element.

## UltimateDestination relationship

The *UltimateDestination* relationship links a node in the lineage graph to its ultimate destination - ie the node at the end of the lineage data flow.  Its attributes are:

* *label* - type of request.
* *description* - description of the request.
* *iscQualifiedName* - qualified name of the associated information supply chain.
* *derivation* - where did the lineage relationship come from?
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).
* *integrationStyle* - Mechanism to flow data and control along the segment.
* *protocol* - Name of the protocol used to connect to the endpoint.
* *frequency* - How frequently is this expected to run? e.g.real-time, hourly, daily, on batch completion?
* *dataExchanged* - A full explanation of what data flows and why.
* *oneWay* - Is the data flowing one-way or bidirectional?
* *hops* - The number of hops along the lineage graph to the ultimate destination organized by type of element.

## DigitalResourceOrigin classification

*[Assets](/types/0/0010-Base-Model)* entities describe [digital resources](/concepts/digital-resource) used by an organization.  The *DigitalResourceOrigin* classification describes the part of the organization that the resource originated in.  For example, it may show that a data set with personal information originated from the Swiss part of the organization and is therefore subject to specific controls.

* *organization* - Identifier of the organization that this resource is from.
* *organizationPropertyName* - Name of the property from the element used to identify the organization property.
* *businessCapability* - Identifier of the business capability where this resource originated from.
* *businessCapabilityPropertyName* - Name of the property from the element used to identify the businessCapability property.
* *otherOriginValues* - Descriptive labels describing origin of the resource.

--8<-- "snippets/abbr.md"