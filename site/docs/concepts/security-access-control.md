<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# Security Access Control

A security access control defines who may perform specific operations on a particular [digital resource](/concepts/digital-resource), such as an [OMAG Server](/concepts/omag-server), a service, or the metadata elements in a [governance zone](/concepts/governance-zone).

This page explains how Egeria uses security access controls to decide whether a request is allowed.  It describes the *Open Metadata Access Security Connector*, which is the [security connector](/features/metadata-security/overview) supplied with Egeria.  A different security connector may use different rules.

Security access controls are stored in the user directory, along with the user accounts and the lists of users.  This is an example of a control for a governance zone called `data-lake`:

```yaml
      data-lake:
        controlDisplayName: Data Lake Zone
        controlTypeName: GovernanceZone
        associatedSecurityList:
          READ:
            - openMetadataMember
          DEFAULT:
            - dataManagementProcess
            - metadataArchitect
            - instanceOwner
```

The `associatedSecurityList` has a list for each operation that is controlled.  The names in each list are the users and groups that may perform the operation.

## The order of the checks

A request must pass each of these checks in turn.  The first one to fail refuses the request.

```mermaid
flowchart LR
    account["User has an<br/>active account"]
    account -- "manage platform<br/>or servers" --> platform["Platform<br/>check"] --> allowed(["Allowed"])
    account -- "work with<br/>metadata" --> server["Server<br/>check"] --> service["Service<br/>check"] --> element["Element<br/>check"] --> allowed
```

| Check | Question | Security access control used | If the control is not defined |
|---|---|---|---|
| Platform | May the user configure, operate or query the servers on this platform? | `admin-services`, `platform-services` or `server-operations` | Every active user is permitted |
| Server | May the user call this server? | The one with the same name as the server | Every active user is permitted |
| Service | May the user call this service? | The one with the same name as the service | Every active user is permitted |
| Element | May the user do this to this element? | The ones with the same names as the zones that govern the element | **No-one** is permitted, through that zone |

* The names of the platform's controls can be changed.  See [the platform metadata security connector](/guides/security/#the-platform-metadata-security-connector).
* The service check uses the service's full name, such as `Asset Maker API` or `Open Metadata Store Services`, rather than the name used in its URL.
* When one user makes a request on behalf of another, the server and service checks are made for both of them.
* A search or list request leaves out the elements that the user may not read, rather than refusing the request.

!!! danger "The connector must be configured"
    None of these checks are made if there is no security connector.  See [Authorization with the metadata security connectors](/guides/security/#authorization-with-the-metadata-security-connectors).

## Choosing the list

The platform, server and service checks always use the control's `DEFAULT` list.

The element check has a specific [operation](#operations-on-elements), such as `READ` or `CLASSIFY`.  The list to use from each zone's control is:

1. The operation's own list, if there is one.
2. For `ATTACH_TO` only, the `READ` list, if there is one.
3. The `DEFAULT` list, if there is one.
4. Otherwise, the zone permits no-one to perform the operation.

Only one list is used.  So a list for a specific operation **replaces** the `DEFAULT` list for that operation, rather than adding to it.  For example, when adding a `CLASSIFY` list, repeat the names from the `DEFAULT` list that should still be able to classify elements.

If the element is in more than one zone, the user only needs **one** of them to permit the operation.

## Who can be on a list

| Name | Who it matches |
|---|---|
| A security role or security group | The users that are members of this [named list](/guides/security/#groups-and-roles) in the user directory, either directly or through another list. |
| `allUsers` | Every user with an active account. |
| `employeeUsers`, `contractUsers`, `externalUsers`, `digitalUsers` | Users with this type of account. |
| `instanceOwner` | The owners of the element (see [below](#zones-and-ownership)). |
| `existingMaintainer` | Users that have already created or updated the element. |
| `newMaintainer` | Users that have not yet created or updated the element.  Use it where a second person must be involved. |
| A userId | That user.  This only works in the control for a governance zone.  Elsewhere, use a role or group. |

`instanceOwner`, `existingMaintainer` and `newMaintainer` depend on the element, and so they only have a meaning in the control for a governance zone.  The names of the special groups [can be changed](/guides/security/#groups-and-roles).

## Zones and ownership

The element check depends on the element's [governance zones](/features/governance-zoning/overview) and on its owner:

* **Zones** come from the element's *ZoneMembership* classification.
* **Owners** are the users listed in the `userIds` property of the element's [*Ownership*](/types/4/0445-Governance-Roles/#ownership-classification) classification.

An element that is [anchored](/concepts/anchor) to another element often has neither.  In this case, it inherits them:

1. If the element has its own classification, use it.
2. Otherwise, use its anchor's classification.
3. If the anchor does not have one either, and it is itself anchored, use the classification of *its* anchor, and so on.

Zones and ownership are worked out separately.  For example, an element can have its own zones and inherit its owner.  An element's own classification replaces the inherited one, rather than adding to it.

The result determines who has access:

| Zones | Result |
|---|---|
| None, and none inherited | Every active user is permitted to perform every operation. |
| A zone with the same name as the user's userId | This is the user's personal zone.  The user is permitted to perform every operation. |
| Any other zone | The user must be on the [chosen list](#choosing-the-list) from the zone's control. |

| Ownership | Who is in the `instanceOwner` group |
|---|---|
| None, and none inherited | No-one |
| `userIds` lists some users | Those users |
| `userIds` is not set, even if `owner` is | Everyone |

[Zones and anchored elements](/features/governance-zoning/overview/#zones-and-anchored-elements) has more detail, including how searches are filtered.

## Operations on elements

These are the names that can be used in the control for a governance zone.

| Operation | Requests that need it |
|---|---|
| `READ` | Retrieve an element, or have it returned from a search or list request. |
| `HISTORY_READ` | Retrieve the previous versions of an element, or of one of its classifications or relationships.  The history of a relationship needs this for the elements at both ends. |
| `CREATE` | Create an element.  It is checked against the zones in the create request. |
| `UPDATE_PROPERTIES` | Change an element's properties, other than its status, or its effectivity dates.  Undo an update.  Change its identifier, type or home.  Link, or unlink, two elements that have the same anchor. |
| `UPDATE_STATUS` | Change an element's status, or undo the change (see [below](#changing-the-status-of-an-element)). |
| `CLASSIFY` | Add or update a classification, other than *ZoneMembership*. |
| `DECLASSIFY` | Remove a classification, other than *ZoneMembership*. |
| `PUBLISH` | Add, update or remove the *ZoneMembership* classification.  This includes [publishing and withdrawing](/features/governance-zoning/overview/#publish-zone-settings) an element. |
| `ATTACH` | Link another element to this one, or update the link.  It is checked on the element that is being changed. |
| `ATTACH_TO` | Link this element to another one, or update the link.  It is checked on the element at the other end from `ATTACH`, along with `READ`. |
| `DETACH` | Remove the link between two elements. |
| `ADD_FEEDBACK` | Add a comment, rating, like or informal tag to an element, or update it. |
| `DELETE_FEEDBACK` | Remove a comment, rating, like or informal tag from an element, or archive, delete, purge or restore it. |
| `DELETE` | Archive, delete, purge or restore an element that is not anchored to another element. |
| `ADD_TO_ANCHOR` | Add an element that is anchored to this one.  This is needed to create an anchored element, or to anchor an existing element. |
| `DELETE_FROM_ANCHOR` | Archive, delete, purge or restore an element that is anchored to this one. |
| `DEFAULT` | Any operation that does not have its own list. |

* **Each type of change needs one operation**, as well as `READ`.  A request that makes more than one type of change needs the operation for each.  For example, linking an existing element to its new anchor needs `ATTACH` as well as `ADD_TO_ANCHOR`.
* **`READ` is checked first.**  Whatever the request is, the user must be able to read the element.  Both ends of a link must be readable.
* **Creating an anchored element** needs `ADD_TO_ANCHOR` on the anchor.  `CREATE` is only needed as well if the new element is given zones of its own.  If the new element is feedback, such as a comment, it needs `ADD_FEEDBACK` instead.
* **Creating an element with a parent** needs the same permission as linking to the parent, unless the new element is anchored to the parent, or shares its anchor.
* **Feedback and history do not follow `READ`.**  If users that can read the elements in a zone should also be able to comment on them, or see their previous versions, add an `ADD_FEEDBACK` or `HISTORY_READ` list.
* **Publishing and withdrawing** both need `PUBLISH`, which is checked in the zones that the element is in before the request.  So the `PUBLISH` list of a zone controls who can move elements out of it: the list of a zone for draft elements controls who can publish them, and the list of a zone for published elements controls who can withdraw them.  The zones that the element is moving to are not checked, so a user, or a connector, can publish an element to a zone that it has no access to.
* **Deleting an element**, whether it is a soft delete, an archive or a purge, may also cover the elements anchored to it and, if *cascadedDelete* is set, the elements nested in it.  The user must be permitted to delete the element that the request is made on, and that covers the anchored elements that are governed by the same zones and ownership.  The others, such as a member with zones of its own, are checked separately.  What happens if one of them is refused depends on the [*strictDelete*](/guides/developer/maintaining-metadata/overview/#elements-that-the-user-is-not-permitted-to-delete) option:
    * `false` (default) - the element is left in place and the rest are processed.  The audit log message `OMAG-GENERIC-HANDLERS-0034` identifies each element that is left.  Its access is still controlled by its own zones and ownership or, where it has none, by those of its former anchor, which are recorded in its *Anchors* classification.
    * `true` - the request fails and nothing is changed.
* **Restoring a deleted or archived element** also restores the elements that were deleted or archived with it, except for those that the user is not permitted to delete.

### Changing the status of an element

`UPDATE_STATUS` controls changes to these properties:

* *contentStatus*, *deploymentStatus*, *activityStatus* and *userDefinedStatus*
* *userDefinedContentStatus*, *userDefinedDeploymentStatus* and *userDefinedActivityStatus*
* *projectStatus*, *incidentStatus* and *annotationStatus*

The new values are compared with the current ones:

| The update changes | Operations needed |
|---|---|
| Only status properties | `UPDATE_STATUS` |
| Only other properties | `UPDATE_PROPERTIES`, even if the request includes the current status |
| Both | `UPDATE_STATUS` and `UPDATE_PROPERTIES` |

This makes it possible, for example, for a reviewer to approve an element that they may not otherwise change.

[Linking elements together](/features/governance-zoning/overview/#linking-elements-together) explains which end of a relationship is checked for `ATTACH`.

## Worked examples

These examples use the `data-lake` control shown at the top of this page.  All users have the `openMetadataMember` role.  *Callie* is a data scientist with no other roles.

???+ example "Adding a data lake folder to a personal collection: allowed"
    Callie links a folder in the `data-lake` zone to a collection in their personal zone.

    1. The collection is being changed, so it needs `ATTACH`.  It is in Callie's personal zone, so this is permitted.
    2. The folder needs `READ`.  Callie is an `openMetadataMember`, so this is permitted.
    3. The folder also needs `ATTACH_TO`.  The zone has no `ATTACH_TO` list, so its `READ` list is used, and this is permitted.

    To stop this, while still letting everyone read the folder, add an `ATTACH_TO` list to the zone:

    ```yaml
              ATTACH_TO:
                - dataManagementProcess
                - metadataArchitect
    ```

???+ example "Updating a folder: depends on its owner"
    Callie changes the description of the folder.  This needs `UPDATE_PROPERTIES`, which has no list, so the `DEFAULT` list is used.  Callie is neither a `dataManagementProcess` nor a `metadataArchitect`, so the result depends on whether they are in the `instanceOwner` group:

    | The folder's Ownership classification | Result |
    |---|---|
    | None | Refused.  The folder has no owners. |
    | `userIds` includes Callie | Allowed |
    | `userIds` lists other users | Refused |
    | `owner` is set, but `userIds` is not | Allowed.  Everyone is an owner. |

???+ example "Creating a file in the folder: refused"
    Callie creates an element that is anchored to the folder.  This needs `ADD_TO_ANCHOR` on the folder.  There is no `ADD_TO_ANCHOR` list, so the `DEFAULT` list is used.  Callie is not on it, and does not own the folder, so the request is refused.

???+ example "Reading a column of a restricted table: refused"
    A table is in the `finance` zone, which Callie may not read.  The table's schema is anchored to the table, and a column is anchored to the schema.  Neither has zones of its own.

    The column inherits the `finance` zone through the schema, so Callie may not read it.  It is also left out of the results of their searches.

???+ example "Publishing one column: allowed"
    The steward of the table adds a *ZoneMembership* classification to the column that puts it in the `data-lake` zone.  This replaces the `finance` zone for the column, so Callie can now read it.  The table, its schema and its other columns are not affected.

    The column has no ownership of its own, so an owner of the table is also an owner of the column.

## Common access control models

The security profession defines a number of approaches to managing access to digital resources:

* Role-Based Access Control (RBAC): Assigns permissions based on user roles, simplifying management and following the principle of least privilege.
* Attribute-Based Access Control (ABAC): Uses user attributes such as location, job title, or time of access to dynamically determine permissions.
* Discretionary Access Control (DAC): Allows resource owners to decide who can access their resources.
* Mandatory Access Control (MAC): Enforces strict policies set by administrators, often used in high-security environments.

Each of these are possible in Egeria using [metadata security](/features/metadata-security/overview) and [governance zones](/features/governance-zoning/overview).

??? info "Further information"

    * The [Security Guide](/guides/security) covers all of the layers of protection in Egeria, including how users log on, and how to configure the security connectors.
    * [Governance Zoning](/features/governance-zoning/overview) describes how zones are defined, assigned to elements and used in searches.
    * [Open Metadata Security](/features/metadata-security/overview) describes the security connectors and their interfaces.
    * The *SecurityAccessControl* open metadata type is described in [Model 0423 Security Definitions](/types/4/0423-Security-Definitions).
    * Security access controls are stored in a [secrets store collection](/concepts/secrets-store-connector).
    * The [Security Officer API](/services/omvs/security-officer/overview) is used to maintain security access controls.


--8<-- "snippets/abbr.md"
