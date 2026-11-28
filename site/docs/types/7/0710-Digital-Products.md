<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project 2020. -->

# 0710 Digital Products

The digital products provide a business perspective on the services and data provided by IT.  When they are linked to the metadata that describes the IT implementation landscape, it provides traceability between the business leaders' perspective of IT and its actual implementation.  This helps to identify how the value/cost of IT delivers value to the business.

![UML](0710-Digital-Products.svg)

## DigitalProduct entity

A digital product describes a collection of digital resources that are produced for a specific type of consumer or purpose.  They conform to a specification and offer guarantees of service.  They may also have [terms and conditions](/types/4/0440-Organizational-Controls) associated with their use.

The *DigitalProduct* entity identifies an element that represents a digital product in metadata.  As such the *DigitalProduct* inherits from [Collection](/types/0/0021-Collections) and has the [Assets](/types/0/0010-Base-Model) for the product's digital resources attached as members.

There are different categories of digital product.  For example:

* A **data product** is an example of a digital product that delivers a collection of data.  Each consumer of the product gets the same data.
* An **insight service** is an example of a digital product that provides information based on query values from the consumer.  Different consumers may receive different results.
* An **embedded feature**, such as a smartphone app, is an example of a digital product that is running in the consumer's environment/hardware.

Digital products are designed to be shared and may be advertised in a marketplace.  They are typically owned and consumed by [teams](/types/1/0115-Teams) responsible for [business capabilities](/types/4/0440-Organizational-Controls).  There is typical a person, or team responsible for development of a digital product.  These relationships are described in [model 0715](/types/7/0715-Digital-Business).

Digital products may be implemented by many [digital resources](/concepts/digital-resource) such as APIs, data sets, and data feeds. 
The design of the processes can be represented by a [Solution component](/types/7/0730-Solution-Components) and linked directly by using the [ImplementedBy](/types/7/0737-Solution-Implementation) relationship to the appropriate digital resource's [Asset](/types/0/0010-Base-Model) entity.  Alternatively, the architecture of a digital process can be described in a [solution blueprint](/types/7/0740-Solution-Blueprints) made up of [solution components](/types/7/0730-Solution-Components).  The solution components have [SolutionPorts](/types/7/0735-Solution-Ports-and-Wires) that describe the inputs and outputs of the solution components.  *SolutionLinkingWire* relationships show how they are linked together.  The solution components can then be linked to the implementing digital resources' Asset entities via the *ImplementedBy* relationship.

A digital product has two lifecycle statues:

* It has optional lifecycle states for its descriptive content defined either by the [*ContentStatus*](/types/0/0010-Base-Model) enumeration, or if *contentStatus==OTHER*, the *userDefinedContentStatus* attribute.
* It has optional lifecycle states for its implementation content defined either by the *DeploymentStatus* enumeration, or if *deploymentStatus==OTHER*, the *userDefinedDeploymentStatus* attribute.

* *deploymentStatus* - Defines the current status of an infrastructure element.
* *userDefinedDeploymentStatus* - Extend or replace the valid deployment statuses with additional statuses controlled through valid metadata values.
* *productName* - Display name of the product.
* *introductionDate* - Date that the product was made available.
* *maturity* - Level of maturity for the product.
* *serviceLife* - Length of time that the product is expected to be in service.
* *nextVersionDate* - Date when the next version is expected to be released.
* *withdrawDate* - Date when the product is expected to be (or has been) withdrawn, preventing new consumers from subscribing.

## DigitalProductDependency relationship

The *DigitalProductDependency* relationship allows an organization to capture the dependencies between digital products.  End 1 (*usedByDigitalProducts*) is the digital product that consumes the data and end 2 (*usesDigitalProducts*) is the digital product that supplies it.  The nature of the dependency is supplied in the *label* and *description* properties.

* *label* - type of request.
* *description* - description of the request.
* *iscQualifiedName* - qualified name of the associated information supply chain.
* *derivation* - where did the lineage relationship come from?
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).

*DigitalProductDependency* is a subtype of the [LineageRelationship](/types/0/0010-Base-Model) and so inherits the *iscQualifiedName* and *derivation* property that associates it with an [information supply chain](/types/7/0720-Information-Supply-Chains).  It is a [multi-link](/concepts/uni-multi-link) relationship because the same pair of digital products may be linked by more than one information supply chain, each needing its own relationship.  The dependencies may be declared explicitly, or derived from the lineage of the assets that make up each digital product.  The network of digital products and their dependencies is called the [data mesh](/concepts/data-mesh).

## DigitalProductCatalog entity

*DigitalProductCatalog* is the top-level [Collection](/types/0/0021-Collections) for a catalog of digital products.  The members of this collection are digital products or folders of digital products.

## DigitalProductFamily entity

A collection of digital products designed to be used together.

--8<-- "snippets/abbr.md"