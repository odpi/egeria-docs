<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project 2020. -->

# Governance Zoning

A *Governance Zone* groups elements together for a specific purpose. It may represent, for example:

* elements that are consumed or managed in a particular way, or 
* elements that should only be visible to particular groups of users, or
* elements processed by particular types of engine.

There may also be zones used to indicate that the element is in a particular state.  

----

![Figure 1](types-of-zones.svg)
> **Figure 1:** Examples of types of zones

For example, [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) use the `quarantine` zone for data assets that have just arrived from an external partner. Such an asset should not be visible to the researchers until it has been cataloged and verified.  The `quarantine` zone limits the visibility of these assets to the onboarding team.  Once the onboarding is complete, the assets are moved to a zone that permits others to see them.

![Figure 2](visiblity-rules-for-governance-zones.svg)
> **Figure 2:** Visibility rules associated with governance zones

## Use cases

Governance zones help to support the following types of use cases:

* Data sovereignty - by defining zones that represent the origin of data and using visibility rules that match consumer to origin.
* Adjustments for legal jurisdiction - by defining zones for each jurisdiction and attaching appropriate rules to each.
* Asset visibility and access control - by defining zones that group elements into 
* Data access control - using the zones assigned to the element [when setting up security tags](/features/synchronized-access-control/overview/#consolidate).
* Maintenance and backup processing - by defining zones that represent different archiving or maintenance requirements.  The engines that perform the automated maintenance work through the list of elements in the relevant zones.
* Understanding dependencies between different parts of the organizations to support the information supply chains - by defining zones for different parts of the organization and visualizing 
* Metering and billing - by defining zones that represent the cost structure of assets and using the zone membership of assets being used to determine the charge.


## Membership of a zone

An element can belong to all, one or many zones.  By default, it belongs to all zones. 

The [ZoneMembership classification](/types/4/0424-Governance-Zones/)  specifies the list of zones that the attached element belongs to via the `zoneMembership` property.  

If zoneMembership is null or empty, the element belongs to all zones, just as if the element had no ZoneMembership classification.  Otherwise, it belongs only to the zones that are listed.  It is added to or removed from a zone by updating the *ZoneMembership* classification.

![Figure 3](asset-in-many-zones.svg)
> **Figure 3:** Use of multiple zones

## Using templates

[Templates](/concepts/template) are a powerful way to define the governance zones for new elements as they are catalogued.

For example, as new data sets are onboarded, the set-up of the templates used by the onboarding process can ensure that the new elements that represent these data sets are assigned to the right zones as they are catalogued in open metadata.  

The zones can then be maintained as needed throughout the lifetime of the assets.  For example, if one of these assets becomes part of a digital product, its zone membership may be updated to match the zones for the overall digital product.  

## Using multiple zones for an element

When designing the governance zones for your organization, it is necessary to take care that the visibility rules associated with an element's zones are complementary rather than conflicting.

Here is an example:

![Figure 4](multi-zone-membership.svg)
> **Figure 4:** Thinking through the meaning of belonging to multiple zones

A user only has to have access through **either** of the listed zones to be able to perform their desired operation on the element.

## Access control through governance zones

When the [Open Metadata Access Security Connector](/features/metadata-security/overview) is configured, it uses an element's zones to decide what each user may do with it:

* An element with no zones is accessible to every user with an active user account.
* Otherwise, the user needs **one** of the element's zones to permit the requested operation.  Each zone's permissions are defined by a [security access control](/concepts/security-access-control) of the same name in the OMAG Server Platform's user directory (see [Defining Governance Zones](#defining-governance-zones) below).
* A zone with the same name as the user's userId is that user's [personal zone](#standard-governance-zones-for-egeria), and gives that user full access.
* **A zone that has no security access control permits no-one.**  The same applies to a zone whose security access control has neither a list for the requested operation nor a `DEFAULT` list.  The element may still be accessible through one of its other zones.

These rules belong to the security connector: the rest of the OMAG Server treats zone names as opaque.  In particular, the personal-zone rule is applied by the Open Metadata Access Security Connector, both when it checks access to an element and when it lists the zones a user can read so that searches can be filtered in the repository (the `pushDownZoneFilter` configuration property).  A different security connector only supports personal zones if it implements the rule itself.

Searches are filtered in the repository by the zones each user may read.  This is on by default, and can be turned off by setting the security connector's `pushDownZoneFilter` configuration property to `false`.  Every element returned is still checked by the security connector, and an element in no zone is returned to every user.

The search filter relies on the zones that the server records in each element's `Anchors` classification: the element's own zones, or its anchor's if it has none.  Values written before the server maintained them, or loaded from an open metadata archive, can be out of date, and an element with out-of-date zones is hidden from the searches of users who may read it - so after an upgrade, some users may see less metadata than before until these values are refreshed.  Run the `resynchronize-anchors-zones` request type of the *Egeria Governance Engine* with no action targets to refresh them, and again after loading an archive.  Corrections to reference copies are sent to the cohort member that owns them.  If any element can not be corrected, for example because that member is not connected, the run completes with `anchors-zones-resync-failed` and the server's audit log names each element.  Setting `pushDownZoneFilter` to `false` restores the earlier behaviour in the meantime, and is also a way to check whether a refresh is needed.

The last rule means that zone security fails closed: a mistyped zone name, or a zone that was never added to the user directory, hides its elements rather than exposing them.  Every governance zone that is used in `zoneMembership` must therefore be defined in the user directory.

To help find zones that have been missed, the *OMAGServerPlatformCataloguer* integration connector checks each [GovernanceZone](/types/4/0424-Governance-Zones) element in open metadata against the user directory of each platform it catalogues.  If the zone has no security access control in that directory, it attaches a `MISSING-ZONE-ACCESS-CONTROL` exception to the GovernanceZone element, naming the platform.  The exception is removed on a later refresh once the security access control has been defined.

## Using zone membership to filter query results

[QueryOptions](/services/omvs) (and by definition SearchOptions too) includes a property called `governanceZoneFilter` that can be used to restrict the results of a query to only those elements that are explicitly in **all** the specified zones.

> Note:
> 
>  * The `governanceZoneFilter` property is a list of zone names.  If multiple zones are specified, then only elements that are members of **all** of the specified zones will be returned. For example, to find all elements that are both in the `digital-products` zone and the `security` zone, you would set `governanceZoneFilter` to `["digital-products", "security"]`.  This can be useful for finding elements that are specific to a community nad in a specific state for example.
>  * An element that has no ZoneMembership classification is, by default, a member of all zones.  However, for this filter, such elements will not be returned.
>  * When a governance zone is applied to an anchor element, all elements anchored to it are in the same zone.  Therefore, governanceoneFilter can be used on all types of elements.
>  * The `governanceZoneFilter` property is ignored if the caller is not authorized to see the element.


## Standard Governance Zones for Egeria

There are a number of standard governance zones defined in Egeria:

* **digital-products** - this is the zone that elements describing digital products belong to.  It is set up to allow read access to all active users, whilst restricting other access to digital product managers (`securityRole=digitalProductManager`) and the integration connectors that manage the products and their subscriptions (`securityGroup=integrationConnector`).  It is also useful as a filter on searches.  Access to digital products is typically controlled by additional governance zones that represent the communities that create and consume these products.
* **egeria-runtime** - this is the zone that elements describing the runtime environment of Egeria belong to.  It is set up to allow read access to all active users, whilst restricting update/delete access to runtime managers (`securityRole=runtimeManager`).
* **security** - this is the zone that links users to the security access controls.  It is set up to restrict all access to security managers (`securityRole=securityManager`), along with the integration connectors and governance engines that maintain and audit the security definitions.  

There is also a feature called the **user's personal zone**.  This is  a governance zone with a name that matches the user's userId.  It gives that user full access to all elements in that zone. 

## Default zone settings

A *User Account* in the secrets store can be configured with a list of zones that will be assigned to new elements created by this user.  This list is called the **defaultZones**.  

If the default zones are not defined for this user then no zones are assigned to the element beyond any passed on the create request.

Typically, the default zones are only specified for automated users such as integration connectors and governance services. These types of components perform a specific function and it is likely that all elements they create can be assigned to the same zones.

Below is an example of the user account for the Jacquard Digital Product Loom.  This integration connector is responsible for dynamically creating the [Open Metadata Digital Product Catalog](/patterns/harvest-and-publish/overview).  Therefore it is reasonable that it has default zones set to `digital-products`.

```yaml
      jacquardnpa:
        userAccountStatus: AVAILABLE
        userAccountType: DIGITAL
        userName: JacquardDigitalProductLoomIntegrationConnector
        otherProperties:
          defaultZones:
            - digital-products
          publishZones:
            - digital-products
```

### Zones for files in a zoned folder

The zones of an element are not inherited from the elements that it is linked to (other than its [anchor](/concepts/anchor)).  A connector that catalogues the contents of a container can pass the container's zones on the request to create each new element, so that the new element is in the right zones from the moment it is created.

The [Data Files Monitor Integration Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/integration-connectors/files-integration-connectors/README.md#governance-zones-and-parent-folders-for-new-files){ target=gh } (and the connectors that extend it) does this for files.  A new file is given exactly the zones of the nearest catalogued folder above it.  A new sub-directory is catalogued as a folder with the zones of the folder above it, before the files in it are catalogued.  The connector's `fallbackZones` configuration property supplies the zones for a file that has no catalogued folder above it, or whose folder has no zones.

The default zones from the connector's user account, described above, are still added to the zones on the request.  Leave them unset for a connector that should create files with only the zones of their folder.

### Cascading a zone change

Changing the zones of a container does not change the zones of its contents.  When they should move together - for example when a folder of results is published - use the *Zone Publisher* governance action service (request type `set-zone-membership` in the [core content pack](/content-packs/core-content-pack/overview)) with its `cascade` request parameter set to `true`.

* The zones in `publishZones` are given to each action target and to the elements beneath it, following the *FolderHierarchy*, *NestedFile* and *CollectionMembership* relationships.
* An element beneath an action target that is in one of the `protectedZones` (default `quarantine`) is not changed, and nor is anything beneath it.  This stops a cascade from quietly releasing something that was deliberately isolated.
* The whole cascade is one engine action, with one completion message that counts the elements changed, unchanged and protected.

## Publish zone settings

The user account above also shows the definition for the **publishZones**.  These are the zones that are set on an element when this user calls the `publishMetadataElement` operation of the [Metadata Expert API](/services/omvs/metadata-expert/overview).  They replace the element's current zones.

There is also a `withdrawMetadataElement` operation. This sets the governance zones of an element back to the **defaultZones** setting for the calling user.  Again, these zones replace the element's current zones, so any zone that was added when the element was published is removed.

The `withdrawMetadataElement` operation is useful when performing remediation work on a metadata element after it has been published.
For example, if a number of changes need to be made to an element and while this is happening, the element should not be visible to general users, calling `withdrawMetadataElement` can be used to hide the element from general users.  Once the updates are complete, the element can be published again to broaden its visibility.

### Publishing an element to everyone

An element with no governance zones is visible to all users.  To say that this is what publishing (or withdrawing) means for a user, define the property with an empty list:

```yaml
      curatornpa:
        userAccountStatus: AVAILABLE
        userAccountType: DIGITAL
        userName: CuratorIntegrationConnector
        otherProperties:
          defaultZones:
            - quarantine
          publishZones: []
```

A property with no value (`publishZones:` or `publishZones: null`) means the same, but the empty list is clearer to the next person reading the user directory.

### When the zones are not defined

If the user's account does not have a `publishZones` property, the `publishMetadataElement` operation fails with a `UserNotAuthorizedException` (`OPEN-METADATA-SECURITY-403-027`) and the element is not changed.  The same is true of `withdrawMetadataElement` when the account has no `defaultZones` property.  The user directory has not said which zones the user may move the element to, and assuming "no zones" would make the element visible to everyone.

This check is made by the [Open Metadata Access Security Connector](https://github.com/odpi/egeria/tree/main/open-metadata-implementation/adapters/open-connectors/metadata-security-connectors/open-metadata-access-security-connector).  A server that runs without a security connector does not use governance zones to control access, and these operations leave the element unchanged.

## Defining Governance Zones

Governance Zones are a type of [security access control](/concepts/security-access-control) that is maintained in the OMAG Server Platform's user directory.  The [Security Officer API](/services/omvs/security-officer/overview) has an operation called `createSecurityAccessControl` that will add a new governance zone to the user directory, along with its associated permissions.  

A summary of the governance zone is created in the open metadata repository by the Secrets Store Monitor integration connector.  This summary is a governance definition of type [GovernanceZone](/types/4/0424-Governance-Zones).  It can be queried using the [Governance Officer API](/services/omvs/governance-officer/overview).  This is useful for users that want to understand which zones to specify in their query requests.  It also forms part of Egeria's security auditing capability. 

![Defining Visibility Rules](defining-visibility-rules.svg)
> **Figure 5:** Defining visibility rules for governance zones
> 1. The Security Officer API is called to create a new governance zone.  This includes the permissions that define the access control rules for the zone. The governance zone is added to the user directory.
> 2. The Secrets Store Monitor integration connector detects the change to the secrets store and updates the governance definition summaries in the open metadata repositories.
> 3. The governance zone summary is a type of governance definition that may be queried using the Governance Officer API.

This is the default definition for the `egeria-runtime`, `digital-products` and `security` zones. 

```yaml
      # Governance Zones Access Controls
      egeria-runtime:
        controlDisplayName: Egeria's Runtime Zone
        controlTypeName: GovernanceZone
        description: Resources describing Egeria's runtime components including the OMAG Server Platform, OMAG Servers, Integration Connectors, Governance Engines and the Governance Services.  The contents of this zone are readable to all, but may only be maintained by the runtime manager processed.
        associatedSecurityList:
          READ:
            - openMetadataMember
          DEFAULT:
            - runtimeManager

      digital-products:
        controlDisplayName: Digital Products Zone
        controlTypeName: GovernanceZone
        description: Resources describing the public digital products that are being managed by Egeria.  The contents of this zone are readable to all, but may only be maintained by the digital product managers and the integration connectors that manage the products and their subscriptions.
        associatedSecurityList:
          READ:
            - openMetadataMember
          DEFAULT:
            - digitalProductManager
            - integrationConnector

      security:
        controlDisplayName: Security Zone
        controlTypeName: GovernanceZone
        description: Resources used by the security team for audit and diagnostic purposes.  It is secured so that only authorized security people, teams and processes can access it.
        associatedSecurityList:
          DEFAULT:
            - securityManager
            - integrationConnector
            - governanceEngine
```
The `associatedSecurityList` defines the permissions for the zone based on the requested operation (`READ`, `DEFAULT` for example, or it may be the name of a service operation).  The `DEFAULT` operation means any operation not explicitly listed.  

Under each operation are the security roles/groups that are permitted to perform that operation.

The `associatedSecurityList` must be nested under the zone's name as shown.  A zone whose lists are missing, or misplaced, has no permissions and so [permits no-one](#access-control-through-governance-zones).

## Zone Membership Profile

The *ZoneMembershipProfile* is a classification attached to the *GovernanceZone* entity describing a governance zone.  It includes counts of all of the members of the zone, and also by type.  The values are calculated by a [Lovelace Insight Service](/patterns/metadata-insight/overview) called the [Zone Membership Profiler Lovelace Service](https://github.com/odpi/egeria/tree/main/open-metadata-implementation/adapters/open-connectors/lovelace-insights).  It also includes the time that the values were calculated.  The Babbage Integration connector that initializes this service is set to refresh once a day by default.

???+ info "Further information"

    * See [Metadata Security](/features/metadata-security/overview) for more information on security in Egeria.
    * See [Model 0424 Governance Zones](/types/4/0424-Governance-Zones) for more information on the GovernanceZone entity.

--8<-- "snippets/abbr.md"