<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/content-status/stable.md"

# Metadata Expert API

The Metadata Expert API provides a comprehensive and advanced API for managing open metadata elements, classifications, and relationships. It is designed for user interfaces and tools that require direct, fine-grained control over metadata and for users who have a deep understanding of the [Open Metadata Types](/types).

Unlike other view services that focus on specific personas or use cases (such as the Glossary Manager or Asset Catalog), the Metadata Expert API provides a generic interface that can be used to work with any type of metadata supported by the open metadata ecosystem.

### Key Features

The service supports a wide range of operations across the metadata lifecycle:

- **Metadata Element Management**: Full lifecycle support for open metadata elements, including creation (directly or from templates), updates, effectivity date management, archiving, and deletion. It also supports publishing and withdrawing elements.
- **Classification Management**: Capability to classify metadata elements, update classification properties and effectivity dates, and declassify elements.
- **Undo and Restore**: Reversing changes - [undoing](#undoing-updates-and-restoring-deleted-elements) the last update to an element or relationship, and restoring elements and relationships that have been soft-deleted or archived.
- **Relationship Management**: Tools for creating and maintaining relationships between metadata elements, including updating relationship properties and detaching elements.
- **Advanced Search and Discovery**:
    - **Search**: Finding elements using search strings, regular expressions, or complex property-based queries.
    - **History**: Retrieving the historical versions and changes for elements, classifications, and relationships.
    - **Anchored Elements**: Exploring elements that are anchored to a specific root element (e.g., all parts of a complex asset).
- **Graph and Relationship Exploration**:
    - **Graph Retrieval**: Retrieving a graph of anchored elements to visualize complex structures.
    - **Relationship Discovery**: Finding relationships between specific elements or groups of elements.
- **Metadata Type Support**: Direct interaction with metadata based on their open metadata types, supporting the full richness of the Egeria type system.
- **Dynamic Type Management**: Adding, updating and deleting open metadata types at runtime (*addTypeDef*, *updateTypeDef*, *deleteTypeDef*, *addEnumDef* and *deleteEnumDef*).  New types are validated against the existing types, homed in the server's local repository, reloaded after the archive types when the server restarts, and shared with the cohort.  Types that came from an open metadata archive or from another cohort member cannot be changed, and a type cannot be deleted while instances of it, or types that refer to it, exist.  The in-memory repository does not keep new types over a restart.
- **Instance Control**: Changing the control information of an element or relationship rather than its properties - re-identifying it (giving it a new [unique identifier](/concepts/guid)), re-typing it (changing its type), or re-homing it (changing the metadata collection that is its [home](/features/metadata-provenance/overview)).  Re-homing runs in the repository that is taking ownership of the instance.

!!! warning "Securing dynamic type management"
    Changes to the type system affect every user of the cohort.  Unless a [security connector](/features/metadata-security/overview) restricts it, any authenticated user can add, update or delete types.


## API operations

The Metadata Expert API has 12 different types of search operation.  The first four retrieve details about a single metadata element.

* getMetadataElementByGUID - Retrieve the metadata element using its unique identifier (guid).
* getMetadataElementByUniqueName - Retrieve the metadata element using its unique name (typically the *qualifiedName* attribute but other attributes can be used if they are unique - such as *pathName* for a file).
* getMetadataElementGUIDByUniqueName - Retrieve the metadata element's unique identifier (guid) using its unique name (again, typically the *qualifiedName* attribute but other attributes can be used if they are unique - such as *pathName* for a file).
* getMetadataElementHistory - Retrieve all the versions of an element.

The next four operations retrieve the relationships linked to an element, and the element attached at the far end of each relationship.

* getAllRelatedMetadataElements - Retrieve the metadata elements connected to the supplied element.
* getRelatedMetadataElements - Retrieve the metadata elements connected to the supplied element via a specific relationship type.
* getAllMetadataElementRelationships - Retrieve the relationships linking the supplied elements.
* getMetadataElementRelationships - Retrieve the relationships linking the supplied elements via a specific type of relationship.

The next command retrieves a graph of elements that are all anchored to the supplied starting element.

* getAnchoredElementsGraph - Return all the elements that are anchored to an element plus relationships between these elements and to other elements.

The next few operations retrieve lists of elements that contain properties (attributes and/or header values) that match the request.

* findMetadataElementsWithString - Retrieve the metadata elements that contain the requested string in any attribute.  The string is interpreted as a simple regular expression.
* findMetadataElements - Return a list of metadata elements that match the supplied criteria.  The results can be returned over many pages.
* findRelationshipsBetweenMetadataElements - Return a list of relationships that match the requested conditions.  The results can be received as a series of pages.

The final two operations allow you to retrieve details of a specific relationship, along with summary information about the elements at each end.

* getRelationshipByGUID - Retrieve the relationship using its unique identifier.
* getRelationshipHistory - Retrieve all the versions of a relationship.

## Undoing updates and restoring deleted elements

The Metadata Expert API has four operations that reverse an earlier change.  They rely on the history that the open metadata repository keeps for each element and relationship (see [Versioning](/features/versioning/overview)).

| Operation | URL (after `/servers/{serverName}/api/open-metadata/{urlMarker}`) | Reverses |
|:--|:--|:--|
| `undoMetadataElementUpdate` | `/metadata-elements/{metadataElementGUID}/undo` | The last update to an element. |
| `undoRelationshipUpdate` | `/related-elements/{relationshipGUID}/undo` | The last update to a relationship. |
| `restoreMetadataElementInStore` | `/metadata-elements/{metadataElementGUID}/restore` | The soft delete or archive that removed an element. |
| `restoreRelationshipInStore` | `/related-elements/{relationshipGUID}/restore` | The soft delete of a relationship. |

Each is a `POST` request with an optional `MetadataSourceRequestBody`.  This carries the `externalSourceGUID` and `externalSourceName` that identify the owner of the element if it comes from an [external metadata source](/features/metadata-provenance/overview), along with the `effectiveTime`, `forLineage` and `forDuplicateProcessing` options.

```
###
# @name undoMetadataElementUpdate
POST {{baseURL}}/servers/{{viewServer}}/api/open-metadata/metadata-expert/metadata-elements/{{metadataElementGUID}}/undo
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "class": "MetadataSourceRequestBody"
}
```

### Undo

An undo puts back the previous version of an element or relationship.

* An update is made to a single element, and so is its undo.  Nothing that is [anchored](/features/anchor-management/overview) to the element is changed.
* The previous version's content is stored as a *new* version, so the version number goes up rather than down and the update that was undone remains in the element's history.
* Because undo always returns to the version before the current one, a second undo reverses the first, reinstating the update.  It does not step back a further version.
* If the element has no previous version, there is nothing to undo and the request fails with an invalid parameter exception.

### Restore

A restore reverses the command that removed an element, whether that was a soft delete or an [archive](/concepts/memento), and reverses all of it.

* Every instance changed by a single delete or archive command carries the same *lastOperationId* in its header.  The restore uses this to locate everything that the command changed, and so it can be requested on any of the elements that the command removed.
* Restoring an element that was deleted with a cascaded delete brings back the elements that were anchored to it, and the relationships that the delete removed - including those to elements outside its anchored graph, provided those elements are still active.
* An element that was removed by a separate, earlier command stays deleted.
* Restoring after an archive removes the *Memento* classifications and takes the `_archivedOn_` suffix off the qualified names.
* `restoreRelationshipInStore` restores a soft-deleted relationship on its own.  Both of its ends must be active.
* A restored element or relationship returns in the state it had before it was removed, as a new version.
* A purged element can not be restored.  Elements deleted before the upgrade to release 6.3 have no *lastOperationId* and are restored one at a time.

There is more information on the different types of delete in the [developer guide](/guides/developer/maintaining-metadata/overview#deleting-metadata).

!!! attention "Undo and restore do not rewrite history"
    Neither operation removes versions from the repository.  The reversal is recorded as a further version of the element, and the versions it reverses can still be retrieved with the history operations and `asOfTime` queries.



## Governance context bundles and the change feed

Two groups of operations help a caller that needs to reproduce, and keep up with, the governance context of its data:

* `getGovernanceContextBundle` and `getGovernanceContextBundles` return the governance context of an element at a point in time - its zones and governance classifications, glossary terms, data classes, governance definitions, licenses, certifications, agreements with their contracts, external references and the same for its schema attributes - as canonical JSON with a SHA-256 fingerprint.  The same governance context always has the same fingerprint, and the bundle for a past `asOfTime` is byte-identical each time it is requested.
* `getMetadataChanges` returns the changes made since a watermark, oldest first, with the watermark for the next request.  Changes that restate the past - an element marked as *Superseded*, a restore, or effectivity dates set in the past - are flagged with the reason.

Both are described in [versioning](/features/versioning/overview/#pinning-down-the-governance-context-at-a-point-in-time).

## Common request options



### Paging

Requests that return multiple results have optional request parameters to specify paging options of *startFrom* and *pageSize*.  If they are not specified, their default value is 0.

* *startFrom* is the starting offset in the total stored metadata.  0 means start with the first result found.
* *pageSize* describes the maximum results to retrieve from each repository in a single request.  A value of 0 means use the server's maximum page size.  The actual number of results returned to the caller may be less if filtering occurs due to, say, security settings.  There may be more is the request is sent to a cohort as a federated query and the repositories have very different content.

So if you were receiving a lot of results over a number of requests, the first request has *startFrom=0* and *pageSize* set to a positive number.  The next request would have *startFrom=startFrom+pageSize* and the same value for *pageSize*.

If no results are found in any connected repository, a null result is returned.  If results are found, but they are all filtered out, then an empty array is returned, indicating to retrieve the next page.  There is more information on paging in the [Developer's Guide](/guides/developer/finding-metadata/overview/#paging).

### Controlling time

The request body of the requests includes the following two options to use time to specify what should be returned.

* effectiveTime - the time that all returned elements should be effective for (see [Effectivity Dating](/features/effectivity-dates/overview)).  Null means any effective time.
* asOfTime - repository time that should be used when retrieving metadata.  Null means use the latest contents.  Specified using [ISO 8601](https://en.wikipedia.org/wiki/ISO_8601) time format.  If no time zone is specified, it defaults to Coordinated Universal Time, UTC (aka GMT or Zulu Time).

### Limiting the status of the results

The *ElementStatus* enum defines the status of an element in the metadata collection.  It effectively defines its visibility to different types of queries.  The [Open Metadata Types](/types) define which statues can be used with each type of element. Typically, it is ACTIVE and DELETED, but some types are more exotic. Most queries by default will only return instances not in the DELETED status. However, the *limitResultsByStatus* field in the request body can be used to define the required statuses of the results returned.  This includes the DELETED status to retrieve elements that are soft-deleted.  These are that values for element status that you can use.

* DRAFT: The content is incomplete.
* PREPARED: The content is in review.
* PROPOSED: The content is ready for review.
* APPROVED: The content is approved.
* REJECTED: The request or proposal is rejected.
* APPROVED_CONCEPT: The request or proposal is approved for development.
* UNDER_DEVELOPMENT: The instance is being developed.
* DEVELOPMENT_COMPLETE: The development of the instance is complete.
* APPROVED_FOR_DEPLOYMENT: The instance is approved for deployment.
* STANDBY: The instance is deployed in standby mode.
* ACTIVE: The instance is approved and in use.
* FAILED: The instance is not in use due to failure.
* DISABLED: The instance is shutdown or disabled.
* COMPLETE: The activity associated with the instance is complete.
* DEPRECATED: The instance is out of date and should not be used.
* OTHER: The instance is in a locally defined state.
* DELETED: The instance has been deleted and is waiting to be purged.  It is kept in the metadata collection to support a restore request.  It is not returned on normal queries.

There is more information on these statuses [here](/concepts/instance-status).

### Ordering results

The request bodies of the requests that request how the results are ordered.

SequencingOrder is used for search requests against a metadata collection.  It defines how the results should to be ordered before they are returned.  This is particularly important when the results are to returned over multiple pages since the caller does not have all the results at once to perform the sort themselves.  The sequencing order values are:

* ANY: return the results in any order.  This is default.
* GUID: return in GUID sequence.  This is used when the caller just needs a consistent order in the order that results are returned.
* CREATION_DATE_RECENT: return in the order that the elements were created with the most recent ones first.
* CREATION_DATE_OLDEST: return in the order that the elements were created with the oldest ones first.
* LAST_UPDATE_RECENT: return in the order of the latest update with the most recent first.
* LAST_UPDATE_OLDEST: return in the order of the latest update with the oldest first.
* PROPERTY_ASCENDING: return in ascending order of the values in a sequencing property.  The sequencing property will be supplied in the *sequencing* parameter.
* PROPERTY_DESCENDING: return in descending order of the values in a sequencing property.  The sequencing property will be supplied in the *sequencing* parameter.

Note: not all repositories support ordering.  The results may vary between repository types.

### Using the urLMarker

Metadata Expert API contains operations that are useful in many scenarios. For that reason it is implemented as a *View Server Generic Service*.  This means that firstly, it is always running in a view server.  Secondly, each of its operations' URL has a segment that is specified as `{urlMarker}`.

![Metadata Expert URLs](metadata-expert-urls.png)
> The `urlMarker` in Metadata Expert OMAS's REST API operations.

This segment of the URL normally takes the URL marker for the particular view service it belongs to.  (For example `metadata-expert` for the Metadata Expert API, or `asset-catalog` for Asset Catalog API).  The `{urlMarker}` allows the use of the URL marker for any view service that is configured in the view server.

???+ tip "How do I find out the URL marker for a service?"
    The URL marker is derived from the name of the requested service - take the short two-word service name, convert to lower case and add a hyphen between the two words - so Feedback Manager API's URL Marker is feedback-manager.


???+ education "If Metadata Expert API is always active, do I need to configure it in my view server?"
    You only need to configure Metadata Expert API if you want to use the `metadata-expert` URL Marker to call the Asset Consumer OMAS in a specific Metadata Access Store.

### Additional request parameters

There are optional request parameters for lineage and duplicate processing requests.

* forLineage (default=false) - set this request parameter to true if this request is to support a lineage query - it will include the [promises](/concepts/promise) representing elements in the graph that are not yet delivered and the [mementos](/concepts/memento) representing elements in the graph that are deleted.
* forDuplicateProcessing (default=false) - set this request parameter to true if the query is supporting deduplication processing and so it turns off the automatic deduplicate processing

## A note on the use of regular expressions (RegEx)

Egeria supports a limited dialect of regular expressions due to the capabilities of the search indexes (such as lucene) and the underlying persistent stores (such as PostgreSQL).  Each regular expression acts on only one property and begins relative to the start of that property, so the use of the caret character (^) is not needed.

### Safeguarding against harmful regular expressions

Complex regular expression have been used to perpetrate a denial of service attack on systems that support them.  Typically this is done using a recursive regular expression.  Egeria protects the metadata access server and backing persistent store by testing each regular expression from users in the view server.  Any regular expression that takes too long to execute is rejected.  A denial of service attack then only has the opportunity to damage the view servers which can be re-spun and scaled out while the governance servers and metadata access servers are protected.



---8<-- "snippets/abbr.md"






