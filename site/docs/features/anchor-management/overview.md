
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# Anchors

*[Anchors](/concepts/anchor)* are [Referenceable](/concepts/referenceable) metadata entities that group other entities together.  They act like containers.  This means, for example, if the anchor entity is deleted, all the entities anchored to this entity are also deleted.   The value of establishing this grouping is to ensure that entities that have little meaning without their anchor entity are cleaned up properly and are not left to uselessly clutter the repository when the anchor is deleted. 

!!! example "Example: personal messages and profiles"
    For example, if a personal message is attached to a [personal profile](/concepts/personal-profile) then that personal profile is its anchor.  If the personal profile is deleted then the personal message is deleted too.

Anchored entities are also bound by the visibility and security restrictions of their anchor, unless they are given [governance zones](/features/governance-zoning/overview#zones-and-anchored-elements) of their own. 

!!! example "Example: Assets"
    For example, [Asset](/concepts/asset) visibility is controlled by [governance zones](/features/governance-zoning/overview). A user can only see an Asset if one of its zones permits them to read it.  Similarly, authorization to perform specific operations on an Asset is granted by the [Open Metadata Security Services](/features/metadata-security/overview).  When a [SchemaType](/types/5/0501-Schema-Elements/#schematype) is attached to an Asset, it is anchored to that Asset. Subsequent requests to read or update the SchemaType will result in visibility and authorization checks for the requesting user being made with respect to its Asset anchor.  The server records the zones of the anchor in the SchemaType's *Anchors* classification, and keeps them up to date when the Asset's zones change.
    
The anchor is also important in [templated cataloguing](/features/templated-cataloguing/overview) where an existing entity is used as a template to create another.  When the template entity is an anchor, it and all the other entities that are anchored to it are duplicated to create the new entry and relationships are created to all other entities that are linked to the template and its anchored entities.

Finally, the organization of metadata elements using anchors is helpful in scoping searches.

## Searching within anchors

The [Anchors](#anchors-classification) classification also records the anchor's *domain* (the open metadata type that its anchor descends from, such as *Asset*) and the *scope* elements it sits under.  This means a search can be restricted to the elements anchored within a particular domain or scope, and the results organized by anchor:

* *findElementsInAnchorDomain* in [Metadata Expert](/services/omvs/metadata-expert/overview) searches elements anchored within a named domain.
* *findElementsInAnchorScope* in [Metadata Expert](/services/omvs/metadata-expert/overview) searches elements anchored under a scope element.
* *findInAssetDomain* in [Asset Catalog](/services/omvs/asset-catalog/overview) searches elements anchored to assets.

Each result describes an anchor and lists the elements anchored to it that matched the search string.

!!! warning "Paging counts matching elements, not anchors"
    The paging parameters (*startFrom* and *pageSize*) apply to the matching elements, before they are grouped by anchor.  A page may therefore hold fewer anchors than *pageSize*, and an anchor whose matches fall on more than one page is returned on each of those pages, with the matches from that page.  Within a page, anchors are listed in the order of their first matching element.

## Anchors classification

The [Anchors](/types/0/0010-Base-Model/#anchors-classification) classification contains the unique identifier (GUID) of an anchor entity.  A GUID is attached to an anchored entity which makes it easier to navigate from an anchored entity to other entities anchored to it.

It also records the [governance zones](/features/governance-zoning/overview#zones-and-anchored-elements) that govern the entity, and the [ownership](/types/4/0445-Governance-Roles/#ownership-classification) of its anchor.  The server keeps these values up to date.


!!! example "Example: SchemaElements and Comments"
    Figure 1 is an illustration of this example, with the addition of an Asset. The entities that have the *Anchors* classification are those that are anchored to the Asset.  This includes entities such as Ratings, Likes and Annotations (from the [Open Survey Framework (OSF)](/frameworks/osf/overview).

    ![Figure 1](/features/anchor-management/anchors-classifications-on-dependant-objects.svg)
    > **Figure 1:** Examples of dependent entities that are anchored to an Asset

If a [GlossaryTerm](/practices/common-data-definitions/anatomy-of-a-glossary), or [InformalTag](/concepts/informal-tag) is attached to an Asset through a relationship, they are not anchored to it. GlossaryTerms and InformalTags are independent entities. They are not anchored to the Asset and hence do not have an Anchors classification. 

[NoteLogs](/concepts/note-log) can be attached to many other Referenceables. They can be set up either to be anchored with a single Referenceable or to be their own anchor to allow then to be attached to and detached from many Referenceables over its lifetime.

!!! example "Example: NoteLog and Referenceables"
    For example, these are cases where the NoteLog is anchored to another Referenceable

    - NoteLogs are used to support the personal blog linked off of the Personal Profile in [Feedback Manager API](/services/omvs/feedback-manager/overview).
    - Assets may have a NoteLog to record "news" for consumers such as planned maintenance and unexpected situations.

    Egeria uses the Anchors classification on a NoteLog to indicate that the NoteLog is tied to the Referenceable it is attached to. 
    The presence of this classification would prevent it from being linked to another Referenceable.

    Figure 2 is an illustration of the additional objects connecting to an asset that do not have the Anchors classification
    because they are not anchored to the Asset.
    Also notice there are two NoteLogs attached to the asset,
    one with the Anchors classification and one without.
    The one with the Anchors classification is anchored to the Asset. The one without the Anchors classification is
    independent of the Asset.
    
    ![Figure 2](anchors-classifications-on-attached-objects.svg)
    > **Figure 2:** Examples of other types of entities that are linked to an Asset but not necessarily anchored there
    
It is worthwhile maintaining the `Anchors` classification because reads of, and updates to the anchored entities will happen many times, and it is rare that an anchored entity will change its anchor during its lifetime.
    

!!! education "Further information"
    - [Generic Handlers](/services/generic-handlers) maintain the Anchors classification.
    - [Open Metadata Type definitions for Anchors classification](/types/0/0010-Base-Model)
    - [Open Metadata security checks for Assets and Connections](/features/metadata-security/overview)
    - [Governance Zones and Assets](/features/governance-zoning/overview)
    - [Cascade Delete](/concepts/cascade-delete)
    


--8<-- "snippets/abbr.md"
