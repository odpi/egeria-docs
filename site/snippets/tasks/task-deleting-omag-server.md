<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Deleting an OMAG server's configuration

Stopping an [OMAG Server](/concepts/omag-server) does not affect its configuration document, so the server can be started again.  If you no longer need the server, use the following commands to delete the configuration documents from the configuration store.

```bash
curl --insecure -X DELETE https://localhost:7443/open-metadata/admin-services/servers/myViewServer/configuration \
  -H "Authorization: Bearer $TOKEN"
```

```bash
curl --insecure -X DELETE https://localhost:7443/open-metadata/admin-services/servers/myMetadataServer/configuration \
  -H "Authorization: Bearer $TOKEN"
```

If you now request the configuration of either server, the default document is returned, as it was at the start of the tutorial.
