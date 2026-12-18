---
hide:
- toc
---

<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# Area 5 Models - Schema, Models and Reference Data

Area 5 is where standards are established.
This includes data models, schema fragments and reference data
that are used to assist developers and architects in using best
practice data structures and valid values as they develop new
capability around the data assets.

![UML Packages](area-5-models-and-schema-overview.svg)

The first set of models describe the structure of data as it is deployed.
These models describe the abstract definition of structured data.

* **[0501 Schema Elements](0501-Schema-Elements.md)**
* **[0505 Schema Attributes](0505-Schema-Attributes.md)**
* **[0507 External Schema Types](0507-External-Schema-Type.md)**
* **[0511 Map Schema Element](0511-Map-Schema-Elements.md)**
* **[0512 Derived Schema Elements](0512-Derived-Schema-Elements.md)**

These next models show how the schema is attached to assets and ports on a process.

* **[0503 Asset Schema](0503-Asset-Schema.md)**
* **[0520 Process Schemas](0520-Process-Schemas.md)**

This next model provides the ability to capture a template for generating schema artifacts for
direct inclusion in an implementation.

* **[0504 Implementation Snippets](0504-Implementation-Snippets.md)**

The next set of models are specializations of the abstract schema elements
described aimed at different types of technology. 

* **[0530 Tabular Schema](0530-Tabular-Schemas.md)**
* **[0531 Document Schemas](0531-Document-Schemas.md)**
* **[0532 Object Schemas](0532-Object-Schemas.md)**
* **[0533 Graph Schema](0533-Graph-Schemas.md)**
* **[0534 Relational Schema](0534-Relational-Schemas.md)**
* **[0535 Event Schema](0535-Event-Schemas.md)**
* **[0536 API Schemas](0536-API-Schemas.md)**
* **[0537 Display Schemas](0537-Display-Schemas.md)**
* **[0538 Directory Schemas](0538-Directory-Schemas.md)**

Data value specification describe the characteristics of data values. For example, the data class specifies logical types of data - such as data, address, credit card, social security number.
A data grain identifies the granularity of a row/object.

* **[0540 Data Value Specification](0540-Data-Value-Specifications.md)**
* **[0541 Data Classes and Data Grains](0541-Data-Classes-and-Data-Grains.md)**

Reference data describes standard sets of data values - such as a list of country codes.

* **[0545 Reference Data](0545-Reference-Data.md)**

Instance metadata identifies schema attributes that contain metadata, rather than business data.

* **[0550 Instance Metadata](0550-Instance-Metadata.md)**

The next set of models describe the content of different types of data models

* **[0565 Design Models](0565-Design-Models.md)**
* **[0570 Metamodels](0570-Metamodels.md)**
* **[0571 Concept Models](0571-Concept-Models.md)**

These models cover the specification of data structures. They are organized in a [data dictionary](/concepts/data-dictionary). 

* **[0580 Data Dictionaries](0580-Data-Dictionaries.md)**
* **[0581 Data Field Implementation](0581-Data-Field-Implementation.md)**
* **[0582 Report Specifications](0582-Report-Specifications.md)**
* **[0583 Folder Layout Semantics](0583-Folder-Layout-Semantics.md)**

The final set captures architecture and design patterns.

* **[0595 Design Patterns](0595-Design-Patterns.md)**

## Further reading

* [Modelling schemas](/concepts/schema)

--8<-- "snippets/abbr.md"
