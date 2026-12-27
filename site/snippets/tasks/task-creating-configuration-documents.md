<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Creating configuration documents for the OMAG Server Platform

The [OMAG Server Platform](/concepts/omag-server-platform) provides a software platform for running [OMAG Servers](/concepts/omag-server).  Each OMAG Server supports selected open metadata and governance services based on its configuration.

In this tutorial you configure two servers:

* **myMetadataServer** is a [metadata access store](/concepts/metadata-access-store).  It has a metadata repository, and the services that other servers use to work with the metadata in it.
* **myViewServer** is a [view server](/concepts/view-server).  It provides the REST APIs, called [view services](/services/omvs), that are designed for people's tools and applications to call.  It has no repository, so it calls *myMetadataServer* to retrieve and maintain metadata.

#### What is a configuration document?

A [configuration document](/concepts/configuration-document) defines the configuration properties for an OMAG server, including the services that it supports.

Configuration documents are typically created using the OMAG Server Platform's [Administration Services](/services/admin-services/overview).  These are REST APIs, and this tutorial calls them with `curl`.  If you prefer to use an HTTP client, such as the one in IntelliJ IDEA, there are ready-made requests in [Egeria-admin-services-server-configuration.http :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/admin-services/Egeria-admin-services-server-configuration.http){ target=gh }.

#### Logging on

The platform needs to know who is making each request.  You log on with a userId and password, and the platform returns a *bearer token* to add to the requests that follow.  The platform that you have started uses the sample user directory for [Coco Pharmaceuticals](/practices/coco-pharmaceuticals), in which `garygeeke` is the administrator.

This command logs on as `garygeeke` and saves the token in a variable called `TOKEN`.

```bash
TOKEN=$(curl --insecure -s -X POST https://localhost:7443/api/token \
  -H "Content-Type: application/json" \
  -d '{ "userId": "garygeeke", "password": "secret" }')
```

The token expires after an hour.  If a request returns nothing at all, repeat this command to get a new token.  Adding `-i` to a `curl` command shows the HTTP status, which is `401` if the token is missing or has expired.

!!! warning "Sample users"
    The sample users and passwords are for learning and testing.  See the [security guide](/guides/security) before setting up a platform for real metadata.

#### Creating the configuration document

If there is no configuration document for a server, requesting its configuration returns a default document.  Try the following command:

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/configuration \
  -H "Authorization: Bearer $TOKEN"
```

The response is in JSON format, on a single line.  To make a response easier to read, add `| python3 -m json.tool` to the end of the `curl` command.  This response contains the following information.  Your `requestId` will be different.  It identifies the request.

```json
{
  "class": "OMAGServerConfigResponse",
  "requestId": "1b817a46-8979-43c7-959a-adab08a70a70",
  "relatedHTTPCode": 200,
  "omagserverConfig": {
    "class": "OMAGServerConfig",
    "localServerURL": "~{egeriaEndpoint}~",
    "localServerUserId": "OMAGServer",
    "secretsStoreProvider": "org.odpi.openmetadata.adapters.connectors.secretsstore.yaml.YAMLSecretsStoreProvider",
    "maxPageSize": 1000,
    "versionId": "V6.0",
    "localServerName": "myMetadataServer"
  }
}
```

* **localServerName** is the name of the OMAG server supplied on the command.
* **localServerURL** is the network address of the platform that the server runs on.  The value `~{egeriaEndpoint}~` is a placeholder.  The platform replaces it with a value from the `platform.placeholder.variables` property in its `application.properties` file.  This means the same configuration document can be used on different platforms.
* **localServerUserId** is the userId that the server uses when it makes requests that do not come from a user.
* **maxPageSize** is the maximum number of results that can be returned by a request.

#### Configuring the metadata access store

The next command sets up the basic properties of the server.  The *secrets store* properties identify where the server finds the credentials it uses to log on to other servers.  The placeholders pick up the sample values from `application.properties`.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/server-properties \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "class": "ServerPropertiesRequestBody",
    "localServerDescription": "Metadata access store for the OMAG server tutorial.",
    "organizationName": "Coco Pharmaceuticals",
    "localServerURL": "~{egeriaEndpoint}~",
    "localServerUserId": "simplenpa",
    "secretsStoreProvider": "~{secretsStoreProvider}~",
    "secretsStoreLocation": "~{egeriaServersSecretsStore}~",
    "secretsStoreCollection": "~{egeriaServersSecretsCollection}~",
    "maxPageSize": 1000
  }'
```

The response shows that the request was successful:

```json
{
  "class": "VoidResponse",
  "requestId": "561696ff-a2bd-4a35-8c4d-b5cedfb6d247",
  "relatedHTTPCode": 200
}
```

!!! tip "Checking the response"
    Check `relatedHTTPCode` in the response from each command.  It is `200` when the request was successful.  Otherwise, the response includes properties such as `exceptionErrorMessage` and `exceptionUserAction` that explain what went wrong and what to do.

If you query the configuration again, you see the new values.  There is also an audit trail that allows you to keep track of the changes made to the configuration document.

```json
{
  "class": "OMAGServerConfigResponse",
  "requestId": "0d749ec0-e694-40fc-88d4-eaac6ebb2d61",
  "relatedHTTPCode": 200,
  "omagserverConfig": {
    "class": "OMAGServerConfig",
    "localServerDescription": "Metadata access store for the OMAG server tutorial.",
    "organizationName": "Coco Pharmaceuticals",
    "localServerURL": "~{egeriaEndpoint}~",
    "localServerUserId": "simplenpa",
    "secretsStoreProvider": "~{secretsStoreProvider}~",
    "secretsStoreLocation": "~{egeriaServersSecretsStore}~",
    "secretsStoreCollection": "~{egeriaServersSecretsCollection}~",
    "maxPageSize": 1000,
    "versionId": "V6.0",
    "localServerName": "myMetadataServer",
    "auditTrail": [
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for local server's owning organization's name to Coco Pharmaceuticals.",
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for local server's description to Metadata access store for the OMAG server tutorial..",
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for local server's userId to simplenpa.",
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for local server's URL root to ~{egeriaEndpoint}~.",
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for maximum page size to 1000.",
      "Thu Dec 24 14:44:49 GMT 2026 garygeeke updated configuration for secrets store."
    ]
  }
}
```

The next command configures the type of metadata repository.  This example uses an in-memory repository, which is useful for testing.  Its contents are lost when the server stops.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/local-repository/mode/in-memory-repository \
  -H "Authorization: Bearer $TOKEN"
```

This adds the configuration for the local repository using default values.  It also adds a default audit log destination, so that the server writes its audit log messages to the console.

Next, enable the [Open Metadata Access Services (OMASs)](/services/omas).  Other servers, such as the view server, call these services to work with the metadata.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/access-services/no-topics \
  -H "Authorization: Bearer $TOKEN"
```

The access services can also send notifications when metadata changes.  The `no-topics` part of the command turns off the notifications, so that you do not need [Apache Kafka](https://kafka.apache.org/) for this exercise.

The last command for this server requests that an [open metadata archive](/concepts/open-metadata-archive) is loaded each time the server starts, to provide some sample metadata.  The name of the archive file is sent in the request body.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/open-metadata-archives/file \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: text/plain" \
  -d 'content-packs/SimpleCatalog.omarchive'
```

Query the configuration again to see the complete configuration document.  It has grown to several hundred lines, because the commands filled in many default values.  This extract shows the access services that are now enabled:

```json
{
  "accessServicesConfig": [
    {
      "class": "AccessServiceConfig",
      "accessServiceName": "Connected Asset Services",
      "accessServiceURLMarker": "connected-asset",
      "accessServiceOperationalStatus": "ENABLED"
    },
    {
      "class": "AccessServiceConfig",
      "accessServiceName": "Open Metadata Store Services",
      "accessServiceURLMarker": "open-metadata-store",
      "accessServiceOperationalStatus": "ENABLED"
    },
    {
      "class": "AccessServiceConfig",
      "accessServiceName": "Open Governance Framework Services",
      "accessServiceURLMarker": "open-governance-service",
      "accessServiceOperationalStatus": "ENABLED"
    }
  ]
}
```

You can ask what type of server a configuration document describes.

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/server-type-classification \
  -H "Authorization: Bearer $TOKEN"
```

The start of the response shows that *myMetadataServer* is a metadata access store:

```json
{
  "class": "ServerClassificationResponse",
  "relatedHTTPCode": 200,
  "serverTypeClassification": {
    "serverTypeName": "Metadata Access Store",
    "serverTypeDescription": "Server that is a metadata access server with its own native open metadata repository.",
    ...
```

#### Configuring the view server

The view server also starts with its basic properties.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myViewServer/server-properties \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "class": "ServerPropertiesRequestBody",
    "localServerDescription": "View server for the OMAG server tutorial.",
    "organizationName": "Coco Pharmaceuticals",
    "localServerURL": "~{egeriaEndpoint}~",
    "localServerUserId": "viewnpa",
    "secretsStoreProvider": "~{secretsStoreProvider}~",
    "secretsStoreLocation": "~{egeriaServersSecretsStore}~",
    "secretsStoreCollection": "~{egeriaServersSecretsCollection}~",
    "maxPageSize": 1000
  }'
```

This command enables all the view services.  The request body tells them to call *myMetadataServer*, and where to find the credentials to use.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/admin-services/servers/myViewServer/view-services \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "class": "ViewServiceRequestBody",
    "omagserverName": "myMetadataServer",
    "omagserverPlatformRootURL": "~{egeriaEndpoint}~",
    "secretsStoreProvider": "~{secretsStoreProvider}~",
    "secretsStoreLocation": "~{egeriaServersSecretsStore}~",
    "secretsStoreCollection": "~{egeriaServersSecretsCollection}~"
  }'
```

Query the configuration of `myViewServer` to see an entry for each view service.

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/admin-services/servers/myViewServer/configuration \
  -H "Authorization: Bearer $TOKEN"
```

Both configuration documents are now complete.  The commands made use of the default values for many of the properties.  There are other commands that customize the configuration document for a specific environment.

!!! education "Further reading"
    This tutorial covers simple OMAG server configurations.  For guidance on configuring other types of OMAG server, see the [Administration Services User Guide](/guides/admin).
