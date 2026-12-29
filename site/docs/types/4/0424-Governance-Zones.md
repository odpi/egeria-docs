
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0424 Governance Zones

A **GovernanceZone** entity describes a collection of elements that are used, or processed in a specific way.
The governance zone definitions define the governance zones in use in the organization and
how they are used.  It is possible to then attach governance policies and other controls to the zone
definitions using the [GovernedBy](0401-Governance-Definitions.md) relationship to show how elements assigned
to a zone should be managed and governed.

Linking the zones in a hierarchy implies that the governance definitions linked to a zone that is higher in
the hierarchy also apply to all governance zones linked underneath it.  However, the access control checks
implemented by the [security connectors](/features/metadata-security/overview) have no awareness of these relationships, which means that such parent-child relationships for access control need to be manually managed in the user directory.

An element may belong to many Governance Zones.  This is defined in the *ZoneMembership* classification.
A classification is used rather than a relationship between the element and the GovernanceZone definition to improve
the performance of the processing since the classification flows with the element.

![UML](0424-Governance-Zones.svg)

There is more information on governance zones in [governance zoning](/features/governance-zoning/overview/).

## GovernanceZone entity

The *GovernanceZone* entity is a [SecurityAccessControl](/types/4/0423-Security-Definitions) that describes a collection of elements that have the same visibility.

* *criteria* - Definition of the types of assets that belong in this zone.

## ZoneHierarchy relationship

The *ZoneHierarchy* relationship links a parent zone to its children.

## ZoneMembership classification

The *ZoneMembership* classification is used to record the zones that an element is a member of.

* *zoneMembership* - The list of governance zones that this element belongs to.

An element that is [anchored](/concepts/anchor) to another element is governed by its anchor's zones unless it has a ZoneMembership classification of its own.  The server records the anchor's zones in the *zoneMembership* property of the element's [Anchors](/types/0/0010-Base-Model) classification.  It uses the element's own zones, or those of its anchor if it has none, to filter searches.  See [Zones and anchored elements](/features/governance-zoning/overview#zones-and-anchored-elements).

## ZoneMembershipProfile classification

The *ZoneMembershipProfile* classification is used to record the number of elements in the attached governance zone for each open metadata type.

* *totalMembership* is the number of anchor elements in the zone.  This is extracted from the setting in the ZoneMembership classifications.
* *typeMembership* is a map from open metadata type name to the anchor elements count of that type in the zone.
* *anchoredTotalMembership* is the anchored element count for the attached governance zone.
* *anchoredTypeMembership* is the statistics describing the types of elements that are members of the zone due to an anchor association.  This profile is derived from the setting of zoneMembership in the Anchors classification.
* *allTotalMembership* is the anchor and anchored elements count for the attached governance zone.
* *allTypeMembership* is the statistics describing the types of elements that are members of the zone either explicitly or via an anchor association.   This profile is the combination of typeMembership and anchoredTypeMembership.
* *analysisTime* is the time when these counts were made.

???+ info "Related information"

    * [Governance Zones in Action](/features/governance-zoning/overview/)
    * [Model 0423 Security Definitions](/types/4/0423-Security-Definitions) show how the security lists assigned to a governance zone are captured in open metadata.
    * The access control enabled by the governance zones is implemented in the [security connectors](/features/metadata-security/overview).
    * The *ZoneMembershipProfile* classification is updated by a [Lovelace service](/patterns/metadata-insight/overview).


--8<-- "snippets/abbr.md"