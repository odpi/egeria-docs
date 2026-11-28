<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0210 Data Stores

[*DataSets*](#dataset-entity), [DataFeeds](#datafeed-entity) and [*DataStores*](#datastore-entity) are types of [*DataAsset*](/types/0/0010-Base-Model#dataset) that represent a collection of data.  The *DataStore* is a physical store, whereas the *DataFeed* is a continual supply of data and *DataSet* is dynamically constructed on request.  This model introduces the *DataSetContent* relationship that shows how *DataSets* are constructed from other [Assets](/types/0/0010-Base-Model).

![UML](0210-Data-Stores.svg)

## DataSet entity

*DataSet* represents a collection of related data. This data does not need to be stored together. The *formula* property describes the logic used to populate the DataSet, *formulaType* describes the notation language used to describe the formula, and *deployedImplementationType* describes the class of technology that this data set belongs to.

* *formula* - Formula that describes the behaviour of the element. May include placeholders for queryIds.
* *formulaType* - Format of the expression provided in the formula attribute.

## DataStore entity

The *DataStore* entity describes a physical [digital resource](/concepts/digital-resource) that supplies data.  The *deployedImplementationType* attribute describes the class of technology that is used in its implementation.  Values for the *deployedImplementationType* attribute can be managed for consistency in a [*deployed implementation type*](/concepts/deployed-implementation-type) valid value set.

* *pathName* - The fully qualified physical location of the data store.
* *storeCreateTime* - Creation time of the data store.
* *storeUpdateTime* - Last known modification time.

## DataFeed entity

*DataFeed* identifies an asset that provides a continuous feed of data. The *deployedImplementationType* attribute describes the class of technology that is used in its implementation. Values for the *deployedImplementationType* attribute can be managed for consistency in a [*deployed implementation type*](/concepts/deployed-implementation-type) valid value set.

## DataSetContent relationship

The *DataSetContent* relationship defines how data is supplied to a [DataSet](/types/0/0010-Base-Model) from a particular [digital resources](/concepts/digital-resource).  The DataSet entity includes a property called *formula*.  This describes the logic that is used to populate the data set.  The formula can include placeholders.  These placeholders are defined by the *queryId* properties in the linked DataSetContent relationships.  The associated *query* property describes how the data from the linked dataContent resource is selected and *queryType* identifies the language that the query is written in.

*DataSetContent* is a subtype of [*LineageRelationship*](/types/0/0010-Base-Model/#lineagerelationship-relationship), so it is part of the lineage graph and inherits *label*, *description*, *iscQualifiedName*, *derivation* and the fingerprint and hash attributes of *StampedRelationship*.  Its attributes are:

* *label* - short summary of the relationship.
* *description* - description of the relationship.
* *iscQualifiedName* - qualified name of the associated information supply chain.
* *derivation* - where did the lineage relationship come from?
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).
* *query* - Query used to extract data, can include placeholders.
* *queryId* - Placeholder for a query.
* *queryType* - Type of query used to extract data.

*DataSetContent* is a [multi-link](/concepts/uni-multi-link) relationship, so that a separate relationship can be recorded between the same data set and digital resource for each information supply chain that uses it.

## DataAssetEncoding classification

The *DataAssetEncoding* classification provides the ability to store details of the data asset's format.

* *encodingType* - Type of encoding scheme used on the data.
* *encodingLanguage* - Language used in the encoding.
* *encodingDescription* - Description of the encoding.
* *encodingProperties* - Additional properties describing the encoding.

## DataScope classification

The *DataScope* classification identifies the scope of the data stored in the [digital-resource(s)](/concepts/digital-resource) represented by the entity it is attached to.  This classification can be attached to any [*Referenceable*](/types/0/0010-Base-Model), but it is typically associated with assets such as *DataStores* and *DataSets*.  The attributes of this classification identify the scope of the data in space and time.

* *minLongitude* - if the data is bound by an area, this is the longitude for bottom-left corner of the bounding box (BBOX) for the area covered by the data.
* *minLatitude* - if the data is bound by an area, this is the latitude for the bottom-left corner of the bounding box (BBOX) for the area covered by the data.
* *maxLongitude* - if the data is bound by an area, this is the longitude for top-right corner of the bounding box (BBOX) for the area covered by the data.
* *maxLatitude* - if the data is bound by an area, this is the latitude for top-right corner of the bounding box (BBOX) for the area covered by the data.
* *minHeight* - if the height above ground is relevant, this is the lowest height that the data covers.
* *maxHeight* - if the height above ground is relevant, this is the highest height that the data covers.
* *dataCollectionStartTime* - this is the start time that the data collection begins.
* *dataCollectionEndTime* - this is the end time that the data collection ends.
* *dataValidityStartTime* - this is the start time that the data is valid.
* *dataValidityEndTime* - this is the end time that the data is valid.
* *dataCoverageStartTime* - if the data is bound by time, this is the start time that the data coverage begins.
* *dataCoverageEndTime* - if the data is bound by time, this is the end time that the data coverage ends.
* *dataScopeType* - the type of data scope that the data covers..
* *scopeElements* - map from name (such as open metadata type name) to guid of the element that defines the scope of the data.
* *additionalProperties* - to support other properties that identify the scope of the data represented by this element.

The *DataScope* classification's attributes are often used to match a digital resource to a [data lens](/concepts/data-lens) that defines the scope of data for a [project](/concepts/project), [team](/concepts/team) or [business capability](/concepts/business-capability).

## StoredOn relationship

The *StoredOn* relationship identifies which storage location is used to store the data.

--8<-- "snippets/abbr.md"