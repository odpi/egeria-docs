<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Calling Open Metadata and Governance Services

Now that both servers are running, it is possible to query the metadata.

Egeria offers a choice of REST APIs to retrieve and maintain metadata, and it is not possible to try them all in this exercise.  This example uses the [Asset Catalog API](/services/omvs/asset-catalog/overview) to search for [assets](/concepts/asset).  Assets represent resources, such as data sets, APIs and servers, that are used by the organization.

The search is made by Peter Profile, so start by logging on as `peterprofile`.

```bash
PETER_TOKEN=$(curl --insecure -s -X POST https://localhost:7443/api/token \
  -H "Content-Type: application/json" \
  -d '{ "userId": "peterprofile", "password": "secret" }')
```

The request is sent to the view server.  The request body contains the search parameters.

```bash
curl --insecure -X POST https://localhost:7443/servers/myViewServer/api/open-metadata/asset-catalog/assets/in-domain/by-search-string \
  -H "Authorization: Bearer $PETER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "class": "SearchStringRequestBody",
    "searchString": "Customer",
    "startFrom": 0,
    "pageSize": 10
  }'
```

The response is long, because it includes details of each asset and of the elements that matched the search.

There are 4 assets in the results: an API, a database schema, a computer and a topic.  This extract shows their main properties:

```json
{
  "class": "OpenMetadataRootElementsResponse",
  "relatedHTTPCode": 200,
  "elements": [
    {
      "class": "AssetSearchMatches",
      "elementHeader": {
        "type": {
          "typeName": "DeployedAPI"
        },
        "guid": "5d6ec7aa-9b13-4286-ad00-af82709a259b"
      },
      "properties": {
        "class": "DeployedAPIProperties",
        "typeName": "DeployedAPI",
        "qualifiedName": "DeployedAPI::global-api-gateway/CustomerDomain/APIs/Customer",
        "displayName": "Customer API",
        "description": "API for interacting with customer master.",
        "versionIdentifier": "1.0",
        "category": "Customer Domain",
        "resourceName": "global-api-gateway/CustomerDomain/APIs/Customer",
        "namespacePath": "global-api-gateway/CustomerDomain/APIs",
        "deployedImplementationType": "REST API",
        "activityStatus": "APPROVED"
      }
    },
    {
      "class": "AssetSearchMatches",
      "elementHeader": {
        "type": {
          "typeName": "DeployedDatabaseSchema"
        },
        "guid": "5335eeac-54b3-4d53-a38c-bd354b33766e"
      },
      "properties": {
        "class": "DeployedDatabaseSchemaProperties",
        "typeName": "DeployedDatabaseSchema",
        "qualifiedName": "DeployedDatabaseSchema::V37B8752.FH567.sys/BRANCH.RETAILSCHEMA",
        "displayName": "RETAILSCHEMA",
        "description": "Retail banking schema.",
        "versionIdentifier": "1.0",
        "category": "Customer Domain",
        "resourceName": "V37B8752.FH567.sys/BRANCH.RETAILSCHEMA",
        "namespacePath": "V37B8752.FH567.sys/BRANCH",
        "deployedImplementationType": "JDBC Relational Database Schema",
        "contentStatus": "ACTIVE"
      }
    },
    {
      "class": "AssetSearchMatches",
      "elementHeader": {
        "type": {
          "typeName": "BareMetalComputer"
        },
        "guid": "c96334c1-64b2-4d0a-ab35-0ce9988e38bc"
      },
      "properties": {
        "class": "BareMetalComputerProperties",
        "typeName": "BareMetalComputer",
        "qualifiedName": "BareMetalComputer::V37B8752.FH567.sys",
        "displayName": "V37B8752.FH567.sys",
        "versionIdentifier": "1.0",
        "category": "Customer Domain",
        "resourceName": "V37B8752.FH567.sys",
        "deployedImplementationType": "Bare Metal Computer",
        "deploymentStatus": "ACTIVE"
      }
    },
    {
      "class": "AssetSearchMatches",
      "elementHeader": {
        "type": {
          "typeName": "Topic"
        },
        "guid": "5f3ebd79-9827-43e2-995c-2fcc6579d98c"
      },
      "properties": {
        "class": "TopicProperties",
        "typeName": "Topic",
        "qualifiedName": "Topic::global-event-bus/CustomerDomain/Topics/CustomerChange",
        "displayName": "CustomerChangeTopic",
        "description": "Topic for distributing updates when a customer status changes.",
        "versionIdentifier": "1.0",
        "category": "Customer Domain",
        "resourceName": "global-event-bus/CustomerDomain/Topics/CustomerChange",
        "namespacePath": "global-event-bus/CustomerDomain/Topics",
        "deployedImplementationType": "Apache Kafka Topic",
        "contentStatus": "ACTIVE"
      }
    }
  ]
}
```

The search looks at the elements that are [anchored](/features/anchor-management/overview) to each asset, as well as at the asset itself.  The `matchingElements` property of each asset lists the elements that matched.  For example, the `CUSTCARD` column is one of the matching elements for the `RETAILSCHEMA` database schema.

!!! tip "Further APIs"
    * The [Open Metadata View Services (OMVSs)](/services/omvs) show the range of APIs offered by Egeria.
    * [Finding Metadata](/guides/developer/finding-metadata/overview) explains how metadata retrieval requests work.
    * Enter **https://localhost:7443/swagger-ui/index.html** into your browser to explore the APIs supported by your platform.
