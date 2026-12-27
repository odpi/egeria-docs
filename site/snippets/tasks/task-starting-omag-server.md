<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Activating OMAG servers in the OMAG Server Platform

Once you have created a configuration document for an OMAG server, you can start the server in the [OMAG Server Platform](/concepts/omag-server-platform).  Start the metadata access store first, because the view server calls it as it starts up.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/platform-services/server-platform/servers/myMetadataServer/instance \
  -H "Authorization: Bearer $TOKEN"
```

The response lists the services that have been activated in the OMAG server:

```json
{
  "class": "SuccessMessageResponse",
  "requestId": "a51fbee7-3f25-4735-9744-1166c3ecc047",
  "relatedHTTPCode": 200,
  "successMessage": "Thu Dec 24 14:44:49 GMT 2026 myMetadataServer is running the following services: [Open Metadata Repository Services (OMRS), Connected Asset Services, Open Metadata Store Services, Open Governance Framework Services]"
}
```

The window where your OMAG Server Platform is running shows the start-up audit log messages.  This extract shows the [open metadata types](/types) being loaded, followed by the sample metadata from `content-packs/SimpleCatalog.omarchive`.  Then the access services are started.

```text
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup OMRS-AUDIT-0064 The Open Metadata Repository Services (OMRS) has initialized the audit log for the Metadata Access Store called myMetadataServer
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Information OMRS-AUDIT-0050 The Open Metadata Repository Services (OMRS) is about to process open metadata archive Open Metadata Types
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Information OMRS-AUDIT-0053 The Open Metadata Repository Services (OMRS) has processed 863 types and 0 instances from open metadata archive Open Metadata Types
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup FILE-OPEN-METADATA-ARCHIVE-STORE-CONNECTOR-0001 Opening file content-packs/SimpleCatalog.omarchive for Open Metadata Archive Store
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Information OMRS-AUDIT-0050 The Open Metadata Repository Services (OMRS) is about to process open metadata archive SimpleComboCatalog
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Information OMRS-AUDIT-0053 The Open Metadata Repository Services (OMRS) has processed 0 types and 65 instances from open metadata archive SimpleComboCatalog
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup SERVER-OPS-0010 The Open Metadata Access Services (OMASs) are starting
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup CONNECTED-ASSET-SERVICES-0003 The Open Connector Framework (OCF) Metadata Management Service has initialized a new instance for server myMetadataServer
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup OMF-SERVICES-0005 The Open Metadata Store Services has initialized a new instance for server myMetadataServer
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup OPEN-GOVERNANCE-0005 The Open Metadata Store Services has initialized a new instance for server myMetadataServer
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup SERVER-OPS-0012 3 out of 3 configured Open Metadata Access Services (OMASs) have started
...
Thu Dec 24 14:44:49 GMT 2026 myMetadataServer Startup SERVER-OPS-0004 The myMetadataServer server has successfully completed start up.  The following services are running: [Open Metadata Repository Services (OMRS), Connected Asset Services, Open Metadata Store Services, Open Governance Framework Services]
```

Now start the view server.

```bash
curl --insecure -X POST https://localhost:7443/open-metadata/platform-services/server-platform/servers/myViewServer/instance \
  -H "Authorization: Bearer $TOKEN"
```

This response lists many more services, because there is a view service for each type of work that people do with metadata:

```json
{
  "class": "SuccessMessageResponse",
  "requestId": "092bedd0-b499-4a17-8e20-d517660bda61",
  "relatedHTTPCode": 200,
  "successMessage": "Thu Dec 24 14:44:54 GMT 2026 myViewServer is running the following services: [Open Metadata Repository Services (OMRS), Community Matters API, Product Catalog API, Classification Explorer API, Asset Maker API, Governance Officer API, People Organizer API, External Links API, Lineage Linker API, Glossary Manager API, Product Manager API, Actor Manager API, Connection Maker API, DevOps Pipeline API, Governance Engine API, My Profile API, Time Keeper API, Data Designer API, Subject Area API, Project Manager API, Asset Catalog API, Metadata Expert API, Template Manager API, Automated Curation API, Collection Manager API, Schema Maker API, Digital Business API, Location Arena API, Action Author API, Multi Language API, Feedback Manager API, Privacy Officer API, Runtime Manager API, Reference Data API, Security Officer API, Notification Manager API, Data Officer API, Data Discovery API, Solution Architect API, Data Engineer API, Valid Metadata API]"
}
```

!!! tip "If the view server does not start"
    A response that includes *HTTP status 401* means that the view server could not log on to the metadata access store.  The sample secrets store, `secrets/egeria-servers.omsecrets`, requests its token from `https://localhost:7443`.  If your platform uses a different port, change the port in this file, and in the `platform.placeholder.variables` property of `application.properties`.  Then restart the platform.

You can ask the platform which servers are running.

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/platform-services/server-platform/servers/active \
  -H "Authorization: Bearer $TOKEN"
```

```json
{
  "class": "ServerListResponse",
  "requestId": "9dbb1d7c-c268-4582-8b52-18fbb4bf29a3",
  "relatedHTTPCode": 200,
  "serverList": [
    "myMetadataServer",
    "myViewServer"
  ]
}
```
