<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0465 Duplicate Processing

Since metadata is being created by many tools, it is possible that the same resource is catalogued multiple times. These duplicate instances are then exposed when the tools are connected together with Egeria.  The duplicate processing types in this model are used by the governance engines and stewards to link entities that are duplicates so that the open metadata ecosystem can ensure consumers of open metadata do not see the duplicates when they query the open metadata repositories.

![UML](0465-Duplicate-Processing.svg)

## PeerDuplicateLink

When a governance engine or steward detects that two elements are duplicates of one another, they are linked using the *PeerDuplicateLink*.  This link on its own indicates a potential duplicate.

* *statusIdentifier* - Defines the status values of a governance action classification.
* *steward* - Unique identifier for the steward performing the action.
* *stewardPropertyName* - Property name for the steward's unique identifier (typically guid or qualifiedName).
* *stewardTypeName* - Type name of the Actor entity identifying the steward.
* *source* - Details of the organization, person or process that created the element, or provided the information used to create the element.
* *notes* - Notes on why decision were made relating to this element, and other useful information.

The link is also used when one element appears to be a *copy* of the content of the other - for example, a directory that has been copied.  A copy is a separate resource rather than a second description of the same resource, so such a link stays at `DISCOVERED` unless a steward decides otherwise, and it carries the evidence:

* *contentMatch* - How the content of the two elements compares, from the [*ContentMatch*](#contentmatch-enumeration) enumeration.
* *likelySourceGUID* - The unique identifier of the element that is likely to be the original.
* *membersMatched* - The number of members - the files in a directory - that are at the same place in both elements and have the same content.
* *membersDiffering* - The number of members that are at the same place in both elements and have different content.
* *membersOnlyAtEnd1* - The number of members that are only in the element at end 1.
* *membersOnlyAtEnd2* - The number of members that are only in the element at end 2.

!!! info "Further information"
    The [Mendel Automated Duplicate Manager](/features/duplicate-management/overview/#linking-the-copies-of-a-folder) creates these links from the content fingerprints recorded by the [folder survey](/egeria-solutions/leveraging-files/overview/#finding-the-copies-of-a-directory).

## ContentMatch enumeration

The *ContentMatch* enumeration records how the content of two elements compares.

| Enumeration | Value | Name      | Description                                                                                                                                      |
|-------------|-------|-----------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| IDENTICAL   | 0     | Identical | The two elements have the same members and each member has the same content.                                                                     |
| SUBSET      | 1     | Subset    | Every member of one element is in the other with the same content, and the other has more members.                                               |
| DIVERGED    | 2     | Diverged  | The two elements share members with the same content, and each also has members that are different from, or missing from, the other.             |
| OTHER       | 99    | Other     | The content of the two elements has not been compared, or compares in another way.  This is the default.                                         |

It is used in the [*PeerDuplicateLink*](#peerduplicatelink) relationship.

## KnownDuplicate

When the duplicate is confirmed (either by a steward, or a governance engine) the *KnownDuplicate* classification is added to the entities that are linked with the *PeerDuplicateLink*.   This classification is detected by metadata retrieval processes and triggers the following duplicate processing:

* When an entity is retrieved either by guid or via a query, and it has the *KnownDuplicate* classification attached, the most recently updated of the peer-linked entities is returned along with a combination of the classifications from itself and each of the entities linked with the *PeerDuplicateLink* relationship.  If there are conflicts in the classifications they are logged in the audit log and the newest classification takes precedence.

* When the relationships linked to an entity with the *KnownDuplicate* classification is requested, the relationships attached to this entity, along with the relationships attached to all entities linked with the *PeerDuplicateLink* relationship.  If there should only be one of a particular type of relationship then the conflicts are logged to the audit log and the newest relationship takes precedence.

There is no special duplicate processing when a relationship is retrieved independently of an entity.

## ConsolidatedDuplicate and ConsolidatedDuplicateLink

It may be that this simple set of survivorship rules and consolidation process is insufficient (or too expensive from a performance perspective).  It is possible for a steward/governance engine to construct and store a consolidated entity with its consolidated classification and relationships.  Such an entity is decorated with the *ConsolidatedDuplicate* classification and is linked to each of the source entities using the *ConsolidatedDuplicateLink* relationship.  Once the *ConsolidatedDuplicateLink* relationship is in place, the simple survivorship rules and peer consolidation process are ignored and the properties, classifications and relationships from the consolidated entity are used for a query to one of the linked entities with the *KnownDuplicate* classification. The steward/governance engine is responsible for the ongoing maintenance of this consolidated entity.

* *statusIdentifier* - Defines the status values of a governance action classification.
* *steward* - Unique identifier for the steward performing the action.
* *stewardPropertyName* - Property name for the steward's unique identifier (typically guid or qualifiedName).
* *stewardTypeName* - Type name of the Actor entity identifying the steward.
* *source* - Details of the organization, person or process that created the element, or provided the information used to create the element.
* *notes* - Notes on why decision were made relating to this element, and other useful information.

## Support for duplicate processing

The [Classification Manager](/services/omvs/classification-explorer/overview) API provides operations for setting up peer duplicates and consolidated entities.

The [Governance Action Services](/concepts/governance-action-service) running in the [Governance Engines](/concepts/governance-engine) can automate the detection of duplicates and the maintenance of consolidated entities.  

??? deprecated "Deprecated types"
    - *KnownDuplicateLink* is deprecated in favor of the two specialized relationships: PeerDuplicateLink and ConsolidatedDuplicateLink.

## ConsolidatedDuplicateLink relationship

Link between a detected duplicate entity and an entity that contains the combined values of this entity and its other duplicates.

--8<-- "snippets/abbr.md"