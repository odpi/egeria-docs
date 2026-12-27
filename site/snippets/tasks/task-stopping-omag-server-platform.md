<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Stopping the OMAG Server Platform

Once you have stopped your OMAG servers, you can stop the [OMAG Server Platform](/concepts/omag-server-platform) using the following command.

```bash
curl --insecure -X DELETE https://localhost:7443/open-metadata/platform-services/server-platform/instance \
  -H "Authorization: Bearer $TOKEN"
```

There is no response to this request, because the platform exits before it sends one.  `curl` reports an *empty reply from server*.  The platform can take up to 30 seconds to finish shutting down.

Alternatively, press `Ctrl-C` in the window where the platform is running.
