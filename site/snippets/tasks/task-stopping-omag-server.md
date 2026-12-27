<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Stopping OMAG servers in the OMAG Server Platform

Once you have finished calling the open metadata and governance APIs, you can stop your servers.  Stop the view server first, because it depends on the metadata access store.

```bash
curl --insecure -X DELETE https://localhost:7443/open-metadata/platform-services/server-platform/servers/myViewServer/instance \
  -H "Authorization: Bearer $TOKEN"
```

```bash
curl --insecure -X DELETE https://localhost:7443/open-metadata/platform-services/server-platform/servers/myMetadataServer/instance \
  -H "Authorization: Bearer $TOKEN"
```

The window where your OMAG Server Platform is running shows the shutdown messages.  These are for *myMetadataServer*:

```text
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown SERVER-OPS-0005 The myMetadataServer server has begun the shutdown process
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown CONNECTED-ASSET-SERVICES-0004 The Open Connector Framework (OCF) Metadata Management Service is shutting down its instance of the connected asset services for server myMetadataServer
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OMF-SERVICES-0012 The Open Metadata Store Services are shutting down its instance for server myMetadataServer
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OPEN-GOVERNANCE-0012 The Open Metadata Store Services are shutting down its instance for server myMetadataServer
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OMRS-AUDIT-0010 The Open Metadata Repository Services (OMRS) is disconnecting the open metadata repositories
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OMRS-AUDIT-0021 The OMRS Topic Listener has disconnected the event bus connectors for topic myMetadataServer.openmetadata.repositoryservices.enterprise.myMetadataServer.OMRSTopic
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OMRS-AUDIT-0011 The Open Metadata Repository Services (OMRS) has disconnected from the open metadata repositories
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown SERVER-OPS-0006 The myMetadataServer server has completed shutdown
Thu Dec 24 14:45:15 GMT 2026 myMetadataServer Shutdown OMRS-AUDIT-0016 The listener thread for the OMRS Topic Connector for topic myMetadataServer.openmetadata.repositoryservices.enterprise.myMetadataServer.OMRSTopic has shutdown
```

Even though the servers have stopped, the platform is still running, and it is possible to query the platform about them.

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/platform-services/server-platform/servers/myMetadataServer/status \
  -H "Authorization: Bearer $TOKEN"
```

You can see that the server is not currently active, and the times when it was active.

```json
{
  "class": "ServerStatusResponse",
  "requestId": "5c6ffaef-2766-4224-85e9-fcb345ad6cd8",
  "relatedHTTPCode": 200,
  "serverName": "myMetadataServer",
  "serverType": "Metadata Access Store",
  "serverEndTime": "2026-12-24T14:45:15.277+00:00",
  "serverHistory": [
    {
      "startTime": "2026-12-24T14:44:49.691+00:00",
      "endTime": "2026-12-24T14:45:15.277+00:00"
    }
  ],
  "active": false
}
```

You can experiment by starting and stopping your server, and trying this status command both while it is running and after it is stopped, to see the different statuses.  As this server has an in-memory repository, it reloads the sample metadata each time it starts.

!!! tip "The platform services"
    Explore the [Platform Services](/services/platform-services/overview) to discover more commands to monitor and control the OMAG Server Platform.
