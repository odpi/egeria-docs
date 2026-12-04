<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Versioning

The word *version* is used in two different ways when people talk about metadata.

* Sometimes it means *"what did this description say last month?"*.  The resource being described has not been replaced, but the metadata about it has been corrected, enriched or reclassified over time, and the earlier state of that metadata is of interest.
* Sometimes it means *"which release of this resource are you talking about?"*.  There is a version 1.0 and a version 2.0 of an API, a schema, a model or a software component, and both are deployed, in use, and need their own description.

Egeria supports both, using two different mechanisms.

| | Repository versioning | Explicit element versions                                                                                                                |
|:--|:--|:-----------------------------------------------------------------------------------------------------------------------------------------|
| What is versioned | The metadata element. | The [resource](/concepts/resource) that the metadata element describes.                                                                  |
| Who creates a new version | The open metadata repository - automatically, on every update. | You (or a connector) - by creating a new element.                                                                                        |
| Where the version is recorded | In the element's header (*version*, *createTime*, *updateTime* ...). | In the element's *versionIdentifier* property, and in its *qualifiedName*.                                                               |
| Number of elements | One element (one [GUID](/concepts/guid)), with a history. | One element (and GUID) for each version.                                                                                                 |
| Versions active at once | One - the latest.  Earlier versions are history. | As many as you need.                                                                                                                     |
| How earlier versions are retrieved | `asOfTime` queries and the history operations. | Ordinary queries using attributes such as *resourceName* and *versionIdentifier*, further controlled by effectivity dates and archiving. |

The two approaches are not alternatives.  Every element that explicitly models a version of a resource is also versioned by its repository, so you can ask what the description of version 2.0 of an API looked like on the day it was released.

## Repository versioning

Each [open metadata repository](/concepts/open-metadata-repository) versions the elements, relationships and classifications that it stores.  There is nothing to switch on and nothing for the caller to do: each time an instance is updated, the repository saves a new version of it and retains the previous one.

The version information is held in the element's header and is returned with the element on every retrieval:

* *version* - the version number.  Egeria's repositories add 1 on each update.
* *createTime* and *createdBy* - when the element was first created and by whom.
* *updateTime* and *updatedBy* - when this version of the element was created, and by whom.
* *maintainedBy* - the list of users that have contributed to the element across all of its versions.

On the view service APIs these appear in the `versions` section of the `elementHeader`:

```json
{
  "elementHeader": {
    "guid": "c3bd1b95-...",
    "versions": {
      "createdBy": "erinoverview",
      "createTime": "2026-03-02T09:14:07.120+00:00",
      "updatedBy": "peterprofile",
      "updateTime": "2026-06-18T15:42:31.004+00:00",
      "maintainedBy": [ "erinoverview", "peterprofile" ],
      "version": 4
    }
  }
}
```

??? info "Repository versions and the cohort"
    The version number does more than record history.  When elements are replicated around an [open metadata repository cohort](/concepts/cohort-member), or loaded from an [open metadata archive](/features/metadata-archiving/overview), the receiving repository compares the incoming version with the one it already holds and only stores the element if it is new, or a later version.  See [metadata provenance](/features/metadata-provenance/overview) for the rules that determine which repository is allowed to create a new version of an element.

### Two time dimensions

Repository versioning gives Egeria *bi-temporal* metadata.  There are four timestamps on every element, relationship and classification, describing two independent time dimensions:

* **Repository time** - *createTime* and *updateTime* record *when the metadata was known* to the repository.  These are maintained automatically and can not be set by the caller.
* **Business time** - *effectiveFrom* and *effectiveTo* record *when the metadata applies* in the real world.  These are the [effectivity dates](/features/effectivity-dates/overview).  They are optional and are set by the caller.

Each has its own option on a query:

| Option | Time dimension | Question it answers | Default (null) |
|:--|:--|:--|:--|
| `asOfTime` | Repository time | What did the repository hold at this moment? | The latest versions. |
| `effectiveTime` | Business time | Which elements are in force at this moment? | Any effective time. |

A query can use both - for example, *"what did we know last Tuesday about what would be in force in January?"*.

### Querying the past with asOfTime

The retrieval operations of the [view services](/services/omvs) accept an `asOfTime` option in the request body.  The time is specified in [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) format.  When it is set, the repository answers the query using the versions of the elements, relationships and classifications that were current at that time, rather than the latest ones.

```json
{
  "class": "GetRequestBody",
  "asOfTime": "2026-04-30T23:59:59.000+00:00"
}
```

The results are returned as ordinary metadata elements, through the same APIs, so anything that can display or process the current metadata can do the same for the metadata as it was.  The whole query is evaluated at that point in time: an element that has since been deleted is returned, a relationship that had not yet been created is not, and a classification that has since been changed shows its earlier properties.

### Retrieving the versions of an element

`asOfTime` returns the one version that was current at a chosen moment.  To see how an element has changed, retrieve its versions as a list using the history operations of the [Metadata Expert](/services/omvs/metadata-expert/overview) API (and the other view services that share its operations):

| Operation | URL (after `/servers/{serverName}/api/open-metadata/{urlMarker}`) | Returns |
|:--|:--|:--|
| `getMetadataElementHistory` | `/metadata-elements/{elementGUID}/history` | The versions of an element. |
| `getClassificationHistory` | `/metadata-elements/{elementGUID}/classifications/{classificationName}/history` | The versions of one of the element's classifications. |
| `getRelationshipHistory` | `/relationships/{relationshipGUID}/history` | The versions of a relationship. |

The request body is optional.  It can limit the versions returned to those that were current in a particular period (`fromTime` and `toTime` - null means unbounded), control the order (`oldestFirst` - the default is newest first) and page through the results (`startFrom` and `pageSize`).

```
###
# @name getMetadataElementHistory
POST {{baseURL}}/servers/{{viewServer}}/api/open-metadata/metadata-expert/metadata-elements/{{elementGUID}}/history
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "class": "HistoryRequestBody",
  "fromTime": "2026-01-01T00:00:00.000+00:00",
  "toTime": null,
  "oldestFirst": true,
  "startFrom": 0,
  "pageSize": 10
}
```

Each entry in the result is a complete copy of the element at that version, with the `versions` section of its header showing who made the change and when.  Comparing adjacent entries shows what changed in each update, which is the basis for audit, for understanding why a query result has changed, and for analysing how actively a description is being maintained.

!!! attention "Support for history depends on the repository"
    The history is kept by the open metadata repository where the element is stored, and the ability to retain it is an optional capability of a repository.  The [repository workbench](/guides/cts/repository-workbench/profiles/instance-versions) of the conformance test suite reports whether a particular repository supports it.  A repository that does not keep history rejects historical requests rather than returning the latest version in their place.

!!! summary "Usage"
    * Repository versioning is always on.  Read the `versions` section of the element header to see which version you have and who last changed it.
    * Use `asOfTime` to reconstruct what a query would have returned at a time in the past - for example, to explain a decision that was made using the metadata as it was then.
    * Use the history operations to list the versions of a single element, relationship or classification for comparison and analysis.
    * Use the governance context bundle to record, as a fingerprint, the governance context that a piece of work ran under.
    * Use the change feed to keep a copy of the metadata up to date, and to hear about restatements.
    * Do not use repository versions to represent different releases of a resource.  Only the latest version is returned by a normal query, so the earlier releases would disappear from the catalog.

!!! attention "Repository history can only go forward"
    The version number is incremented each time an element is updated.  If an update is undone, the previous version's attributes are restored, but the version number is incremented.  Similarly, if a deleted element is restored, its previous state before deletion is restored, but the version number is incremented.  The undo and restore operations are described in the [Metadata Expert API](/services/omvs/metadata-expert/overview#undoing-updates-and-restoring-deleted-elements).

### Pinning down the governance context at a point in time

`asOfTime` answers one query.  A process that needs to record *which governance context it ran under* - for example, a simulation run that must later show which definitions, classifications and agreements applied to its inputs - needs something it can store and compare.  The *governance context bundle* is that: the governance context of one element at a point in time, written in a canonical form and identified by its fingerprint.

The bundle for an element contains:

* the element's unique identifier, type and qualified name;
* its governance classifications - the classifications whose [purpose](/concepts/classification-purpose) is *governance* (such as *Confidentiality*, *Retention*, *Ownership* and *Sealed*) plus its [governance zones](/concepts/governance-zone);
* the [glossary terms](/concepts/glossary-term) assigned to it (*SemanticAssignment*), its data value specifications such as data classes (*DataValueDefinition*) and its valid values (*ValidValuesAssignment*);
* the governance definitions that govern it (*GovernedBy*), and its *License* and *Certification* relationships;
* the agreements that it is an item of (*AgreementItem*), each with the contracts linked to the agreement (*ContractLink*);
* its external references (*ExternalReferenceLink*); and
* the same for each schema attribute in its schema.

Each related element is included with its properties and its own governance classifications, so a change to the definition of an assigned glossary term changes the bundle.  The element's own descriptive properties are not part of its governance context, and neither are the properties that record when the context was last checked (for example, when a seal was last verified).

| Operation | URL (after `/servers/{serverName}/api/open-metadata/{urlMarker}`) | Returns |
|:--|:--|:--|
| `getGovernanceContextBundle` | `/metadata-elements/{elementGUID}/governance-context-bundle` | The bundle for one element. |
| `getGovernanceContextBundles` | `/metadata-elements/governance-context-bundles` | A bundle for each element listed in `elementGUIDs`, all read at the same time, in the order of their unique identifiers. |

```
###
# @name getGovernanceContextBundle
POST {{baseURL}}/servers/{{viewServer}}/api/open-metadata/metadata-expert/metadata-elements/{{elementGUID}}/governance-context-bundle
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "class": "GovernanceContextBundleRequestBody",
  "asOfTime": "2026-12-03T10:15:30.000+00:00"
}
```

```json
{
  "class": "GovernanceContextBundlesResponse",
  "relatedHTTPCode": 200,
  "bundles": [ {
    "elementGUID": "f2a1...",
    "asOfTime": "2026-12-03T10:15:30.000+00:00",
    "effectiveTime": "2026-12-03T10:15:30.000+00:00",
    "bundleFormat": "egeria-governance-context/1",
    "fingerprintAlgorithm": "SHA-256",
    "fingerprint": "9c1d...",
    "canonicalBundle": "{\"bundleFormat\":\"egeria-governance-context/1\",\"classifications\":[...],\"element\":{...},\"governanceRelationships\":[...],\"schemaAttributes\":[...]}"
  } ]
}
```

The bundle is computed when it is requested - nothing is stored.  `asOfTime` is the repository time to read at, and `effectiveTime` selects the classifications and relationships that were in force (it defaults to the `asOfTime`).  When `asOfTime` is left out the bundle describes now, and the response says which time that was.

The `canonicalBundle` is JSON text written so that the same governance context always produces the same bytes:

* the members of each object are in ascending order of their names, and there is no whitespace between tokens (the style of [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785));
* lists are sorted: classifications by name; relationships by relationship type, then the unique identifier of the related element, then the unique identifier of the relationship; schema attributes by unique identifier;
* members with no value are left out;
* dates are ISO 8601 strings in UTC with milliseconds; whole numbers are digits; floating point numbers are strings; and
* the text is UTF-8.

The `fingerprint` is the SHA-256 digest of those bytes in lowercase hexadecimal.  The requested times are returned alongside the canonical bundle rather than inside it, so two bundles have the same fingerprint exactly when they describe the same governance context - whenever they were requested.  Requesting the bundle again for the same `asOfTime` returns the same bytes, however much has changed since.  A caller can store just the fingerprint, and check its own copy of a bundle by hashing the `canonicalBundle`.

!!! attention "A replay is only as stable as the history beneath it"
    The bundle for a past time is reproduced from the versions that the repository keeps.  A [purge](/guides/developer/maintaining-metadata/overview#deleting-metadata) removes those versions, so the bundle for a time when a purged element was part of the context is different after the purge.

### Following the changes with a watermark

The history operations show how one element has changed.  A consumer that keeps its own copy of part of the metadata - a cache, a search index, a downstream catalog - needs the opposite view: *everything that has changed since I last looked*.  The change feed provides it.

```
###
# @name getMetadataChanges
POST {{baseURL}}/servers/{{viewServer}}/api/open-metadata/metadata-expert/metadata-changes/since-watermark
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "class": "MetadataChangesRequestBody",
  "watermark": "2026-12-03T10:15:30.000+00:00",
  "maxChanges": 100
}
```

The response is a list of changes, oldest first, a `nextWatermark` and a `caughtUp` flag.  The caller stores the `nextWatermark` and passes it as the `watermark` of its next request.  Every change earlier than the `nextWatermark` has been returned and none at, or after, it has, so following the watermarks returns each change exactly once.  Leaving the `watermark` out starts from the earliest change that the repository holds.

Each change is one new version of an element, a relationship or a classification:

| Property | Meaning |
|:--|:--|
| `changeCategory` | `ELEMENT`, `RELATIONSHIP` or `CLASSIFICATION`. |
| `changeType` | `CREATED` (the first version the repository has), `UPDATED`, `DELETED` (a soft delete, or a classification being removed) or `RESTORED`. |
| `elementGUID`, `relationshipGUID`, `classificationName` | What changed.  A classification change names the element that the classification is attached to.  A relationship change also gives `elementGUIDAtEnd1` and `elementGUIDAtEnd2`. |
| `typeName`, `version`, `status`, `previousStatus` | The type, the new version number, and the status after and before the change. |
| `changeTime` | When the change was made.  Reading the element with this as the `asOfTime` returns it as the change left it. |
| `effectiveFromTime`, `effectiveToTime` | The [effectivity dates](/features/effectivity-dates/overview) of the new version. |
| `updatedBy`, `lastOperationId` | Who made the change, and the identifier shared by all of the changes made by the same command (for example, a cascaded delete). |
| `restatement`, `restatementReasons` | Whether, and why, the change restates the past - see below. |

The change does not carry the properties of the element.  The consumer retrieves what it needs - the element, or its [governance context bundle](#pinning-down-the-governance-context-at-a-point-in-time) - using the `changeTime` as the `asOfTime`.

A change is only returned to a caller that is able to read the element it was made to, as the element was at the time of the change - or, for a delete, just before it.  The check is the same as for any other retrieval, so an element in a [governance zone](/concepts/governance-zone) that the caller can not see does not appear in the caller's feed.  A change to a relationship is returned when the caller can read the elements at both of its ends.

#### Restatements

Most changes record something new.  A *restatement* is a change that alters what was previously understood to be true, so a consumer may need to revisit conclusions it has already drawn rather than simply applying the change.  A change is marked as a restatement, with one or more reasons, when:

| Reason | The change |
|:--|:--|
| `SUPERSEDED` | adds the [*Superseded*](/types/2/0265-Analytics-Assets/#superseded-classification) classification to an element: it has been replaced and is no longer the one to use. |
| `RESTORED` | brings back a deleted element, relationship or classification.  A consumer that acted on the delete needs to reinstate it. |
| `BACK_DATED_EFFECTIVITY` | sets an effectivity date to a time before the change was made, so it alters what was in force in the past. |

#### What to expect from the feed

* **Changes settle before they appear.**  A change is stamped with the time its request started and becomes visible when the request completes.  The feed therefore stops two seconds short of now, so that the watermark never moves past a change that is about to appear.
* **Pages end between change times.**  `maxChanges` is the number of changes wanted (the default is 500).  The changes made at the same millisecond are never split across pages, so a page can hold more than `maxChanges`.
* **An empty page still moves the watermark.**  When nothing has changed, or the caller can not see the elements that changed, the list of changes is empty and `nextWatermark` advances to the end of the period that was checked.  The `caughtUp` flag in the response is `true` when the watermark has reached the latest settled change; when it is `false` there is more to retrieve now, even if the page was empty.
* **A purge leaves nothing behind.**  A soft delete is a version of the element and so it is reported.  A purge removes every version of the element; it is used for legal or space reasons and, by design, no record of the purged element remains - not in the repository and not in this feed.  The changes to a purged element stop appearing and the purge itself is not reported.  A consumer that must notice purges compares what it holds with the repository from time to time.
* **An undo is an update.**  Undoing an update creates a new version with the earlier values.  It appears as an `UPDATED` change and is not marked as a restatement.
* **The feed comes from the local repository's history.**  It is an optional capability of a repository: the PostgreSQL and in-memory repositories provide it, and a repository that does not keep versions rejects the request.  The changes are those stored by the metadata access store's own repository, including the reference copies it saves of elements from other members of a [cohort](/concepts/cohort-member).  A reference copy carries the time it was changed in its home repository, so one that arrives late can fall before a watermark that has already passed.

## Explicit element versions

Repository versioning assumes that only the latest version matters day-to-day.  That is not true when it is the *resource* that has versions and more than one of them is active at once:

* Version 1 of an API is still being called while consumers migrate to version 2.
* Three releases of a software component are deployed to different environments.
* A data set is published each month and consumers choose which edition to use.
* A new version of a schema is being designed while the current version is in production.

In these cases, each version of the resource is catalogued as its own metadata element.  Each element has its own GUID, its own properties, classifications and relationships (so each version can have its own schema, owner, lineage, deployment location and so on), and its own repository history.

```mermaid
flowchart LR
    subgraph "Explicit versions - one element for each version of the resource"
        direction LR
        V1["Customer API<br/>versionIdentifier: 1.0<br/>(archived)"]
        V2["Customer API<br/>versionIdentifier: 2.0<br/>(effective)"]
        V3["Customer API<br/>versionIdentifier: 3.0<br/>(effective from January)"]
    end
    subgraph "Repository versions of the 2.0 element"
        direction LR
        R1["version 1"] --> R2["version 2"] --> R3["version 3<br/>(latest)"]
    end
    V2 -.- R3
```
> **Figure 1:** Three versions of a resource modelled as three elements.  Each of these elements has its own sequence of repository versions.

### Identifying the version

The [*Referenceable*](/concepts/referenceable) type, which is the supertype for most open metadata elements, has a *versionIdentifier* property for this purpose.  It is a string that is managed by the caller, so it can follow whatever convention the resource uses - `2.0`, `V6.3-SNAPSHOT`, `2026-10`, `draft`.

Since each version is a separate element, and a *Referenceable*'s *qualifiedName* must be unique, the *versionIdentifier* value forms part of the *qualifiedName*.  This is the convention followed by the [templates](/features/templated-cataloguing/overview) supplied with Egeria.  For example, the qualified name defined in the template for a CSV tabular data set is:

```
CSV Tabular Data Set::~{directoryPathName}~::~{tableName}~::~{versionIdentifier}~
```

The [placeholder](/concepts/placeholder) for *versionIdentifier* is replaced when the template is used, so each new version catalogued with the template receives a distinct, predictable qualified name.

### Retrieving all of the versions

The properties that identify the resource, rather than the version, tend to be the same across all of its versions:

* *resourceName* - the name of the resource as it is known in its technology.
* *namespacePath* - the qualifying name that locates the resource amongst others of its type.
* *pathName* - the fully qualified location of a file, folder or data store.
* *displayName* - the name shown to people.

This consistency means that a single query on one of these properties (using a *find* or *get by name* operation) returns the elements for all versions of the resource, each identifying itself through its *versionIdentifier*.  Searching on the *qualifiedName* with the version left off the end has the same effect.  The caller can then present the list, select the latest, or select the one that matches the version in use.

This only works if the values are kept consistent.  If *resourceName* includes the version number in one element and not in the next, the versions no longer line up.  Keep the version in *versionIdentifier* and *qualifiedName* and out of the other naming properties.

### Controlling which versions are visible

As versions accumulate, returning all of them on every query becomes unhelpful.  There are two ways to control which versions are returned, and they suit different stages of a version's life.

???+ info "Effectivity dating"
    [Effectivity dates](/features/effectivity-dates/overview) give you fine control over which versions are visible to a query.  Each version's element has its *effectiveFrom* and *effectiveTo* dates set to the period when that version of the resource is in service.  The periods may overlap where versions are active at the same time.

    * A query with `effectiveTime` set to the current time returns only the versions that are in service now.
    * A query with `effectiveTime` set to a future time shows the versions that will be in service then, which allows a new version to be catalogued, reviewed and linked to its consumers before it is released.
    * A query with `effectiveTime` set to a time in the past shows which versions were in service then.
    * A query with a null `effectiveTime` ignores the effectivity dates and returns every version.

    The effectivity dates can be set on relationships and classifications too, so it is possible to describe not only when a version is in service, but when a particular consumer moves from one version to the next.

???+ info "Archiving"
    Archiving is for versions that are no longer in service and are only needed to explain [lineage](/features/lineage-management/overview).  An archived element is classified as a [*Memento*](/concepts/memento).  It remains in the repository, with all of its relationships, but is only returned to requests that set the `forLineage` option.  The result is that the version disappears from searches and other day-to-day queries, but still appears in a lineage graph that shows, for example, which version of a process produced a report two years ago.

    An element is archived using its *delete* operation, with the `deleteMethod` option set to `ARCHIVE`.  The archive date is added to the element's *qualifiedName*.  An archived element can be restored.  See [deleting metadata](/guides/developer/maintaining-metadata/overview#deleting-metadata) for the details.

The two can be used in sequence: effectivity dates manage a version through its planned, active and retired stages, while it may still be of interest to people looking for resources to use; archiving takes over when the version has been decommissioned and its only remaining value is historical.

Notice the difference from an `asOfTime` query.  An `effectiveTime` or `forLineage` query returns the *latest* description of an older version of the resource.  An `asOfTime` query returns an *older description* of whichever elements matched.

!!! summary "Usage"
    * Create a separate element for each version of a resource when more than one version needs to be visible at once, or when the versions differ in their relationships - not just their properties.
    * Set *versionIdentifier* on each element and include its value in the *qualifiedName*.  Using templates makes this consistent.
    * Keep *resourceName*, *namespacePath*, *pathName* and *displayName* the same across the versions so that one query returns them all.
    * Use effectivity dates when you need to control which versions are visible at a particular time, including versions that are planned.
    * Archive a version when it is no longer in service and is only needed for lineage.

## Choosing between them

```mermaid
flowchart TD
    A{What has changed?} -- The description of the resource --> B[Update the element]
    B --> C[Repository versioning<br/>asOfTime and history operations]
    A -- The resource has a new version --> D{Is the earlier version of the resource<br/>still needed in the catalog?}
    D -- No --> B
    D -- Yes --> E[Create a new element with a new versionIdentifier]
    E --> F{What is the earlier version needed for?}
    F -- Still in service, or<br/>visibility changes on a set date --> G[Effectivity dates]
    F -- Lineage only --> H[Archive]
```
> **Figure 2:** Choosing how to record a change

??? education "Further information"
    * [The Fourth Dimension](/egeria-solutions/fourth-dimension/overview) describes how `asOfTime`, effectivity dates and context events work together.
    * [Historical queries and effectivity dates](/features/effectivity-dates/overview).
    * [Finding metadata](/guides/developer/finding-metadata/overview) and [maintaining metadata](/guides/developer/maintaining-metadata/overview) in the developer guide describe the options on the query, update and delete requests.
    * The structure of the [element header](/concepts/open-metadata-instances/#instanceauditheader) in the open metadata repositories.

--8<-- "snippets/abbr.md"
