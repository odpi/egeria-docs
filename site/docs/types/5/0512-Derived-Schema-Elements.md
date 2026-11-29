---
hide:
- toc
---

<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0512 Derived Schema Elements

Derived schema elements access other data, possibly in the same or a different asset to generate/derive the values for the attribute.  Examples of this are [database views](/types/5/0534-Relational-Schemas) and [derived database columns](/types/5/0534-Relational-Schemas).

![UML](0512-Derived-Schema-Elements.svg)

## CalculatedValue classification

The *CalculatedValue* classification contains the *formula* attribute which is set to the query that retrieves the data, *formulaType* describes the notation language used to describe the formula.  There are optional links to *DerivedSchemaTypeQueryTarget* to identify which schema elements are accessed by the formula. The formula may contain placeholders that refer to the *queryId* in *DerivedSchemaTypeQueryTarget*.  Alternatively, the query can be expressed complement using the *query* and *queryType* attributes.

* *formula* - Formula that describes the behaviour of the element. May include placeholders for queryIds.
* *formulaType* - Format of the expression provided in the formula attribute.

## DerivedSchemaTypeQueryTarget relationship

The *DerivedSchemaTypeQueryTarget* relationship identifies the schema elements that are queried to generate all or part of the value for the attribute at end 1.  It is a subtype of [*LineageRelationship*](/types/0/0010-Base-Model/#lineagerelationship-relationship), so it is part of the lineage graph.

* *query* - Query used to extract data, can include placeholders.
* *queryId* - Placeholder for a query.
* *queryType* - Type of query used to extract data.
* *label* - Short summary of the relationship (inherited).
* *description* - Description of the relationship (inherited).
* *iscQualifiedName* - Unique name for the associated Information Supply Chain (inherited).
* *derivation* - Where the relationship came from, if it was derived rather than asserted (inherited).
* *fingerprint* - A string value that represents the content that this relationship represents (inherited).
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint, when present (inherited).
* *hash* - A long value that represents the content that this relationship represents (inherited).
* *hashAlgorithm* - The algorithm used to generate the hash, when present (inherited).

--8<-- "snippets/abbr.md"