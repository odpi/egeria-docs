
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0445 Governance Roles

Although we aim to automate governance as much as possible, it is often necessary to assign responsibility for specific actions to specific people.

![UML](0445-Governance-Roles.svg)
> Figure 1: Assignment of Governance Roles

## GovernanceRole entity

In Figure 1, the responsibilities of someone assigned to manage a particular aspect of governing a resource or related element ([Referenceable](/types/0/0010-Base-Model)) is represented by a *GovernanceRole* entity. Since *GovernanceRole* inherits from [PersonRole](/types/1/0112-People)an individual is assigned the Governance Role through the [PersonRoleAppointment](/types/1/0112-People)relationship.

* *domainIdentifier* - Identifier of the governance domain that recognizes this process. Zero typically means 'any' domain.

## Ownership classification

Ownership is assigned to an element by adding the *Ownership* classification to it. This classification can assign ownership as an [ActorProfile](/types/1/0110-Actors), [UserIdentity](/types/1/0110-Actors) or [PersonRole](/types/1/0112-People).  The *userIds* property is used by the security connector if you want to restrict access to the resource based on the ownership.

* *owner* - Identifier of the person or process who is accountable for the proper management of the element or related resource.
* *ownerTypeName* - Type of element that describes the owner.
* *ownerPropertyName* - Name of the property from the element used to identify the owner.
* *userIds* - A list of user identifiers (userIds).  These are the users that the security connector treats as the owners of the element.  If the classification has no *userIds*, everyone is treated as an owner.  If an element has no Ownership classification, it has no owners.
* *additionalProperties* - Details of the owner as known to the source of the ownership, recorded whether or not the owner has been resolved to an element in open metadata.  For example, the [OpenLineage cataloguer](/egeria-solutions/leveraging-open-lineage/overview) records the owner name and type from an OpenLineage ownership facet here, so that the original identity is preserved even when it is matched to an *ActorProfile*.

The server copies the *owner*, *ownerTypeName*, *ownerPropertyName* and *userIds* properties to the [*Anchors*](/types/0/0010-Base-Model/#anchors-classification) classification of every element that is [anchored](/concepts/anchor) to the owned element, and updates them when the *Ownership* classification is added, changed or removed.  The *additionalProperties* are not copied.  See [Zones and anchored elements](/features/governance-zoning/overview#zones-and-anchored-elements).

--8<-- "snippets/abbr.md"