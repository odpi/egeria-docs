<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

### Starting the OMAG Server Platform

The OMAG Server Platform's `assembly/platform` directory contains a Java Archive (Jar) file for the [OMAG Server Platform](/concepts/omag-server-platform) itself along with a directory of libraries.

The name of the Java Archive (Jar) file will depend on the release of Egeria that you have installed.  In this example, the release is **6.4**.

```bash
$ cd platform
$ ls
LICENSE                               distribution-hub                      logs
NOTICE                                extra                                 omag-server-platform-6.4.cdx.json
README.md                             keystore.p12                          omag-server-platform-6.4.jar
application.properties                landing-area                          secrets
content-packs                         lib                                   truststore.p12
data                                  loading-bay
```

The OMAG Server Platform is started with the `java` command.

??? tip "Checking your Java installation"
    Ensure you have a Java runtime at Version 21 or above installed on your machine. Check the version of Java you have with the command **java -version** and [install the appropriate version](/education/tutorials/building-egeria-tutorial/overview) if needed. You only need the JRE but select the JDK if you expect to also write some Java code.

Start the OMAG server platform with the following command:

```bash
java -Dloader.path=lib,extra -Dstartup.server.list= -jar omag-server-platform*.jar
```

This starts the platform listening on port `7443`.  It keeps running until you stop it, so use a new window for the commands in the rest of this tutorial.

The `-Dstartup.server.list=` parameter starts the platform without any servers.  The `application.properties` file lists some sample servers that are normally started with the platform.  They are not needed for this tutorial, and some of them need [Apache Kafka](https://kafka.apache.org/) to be running.

??? tip "Using a different port"
    Add the `-Dserver.port` parameter before the `-jar` parameter if you wish the platform to listen on a different port, for example `-Dserver.port=7444`.  Multiple instances of the OMAG Server Platform may run on a single machine (or in the same container), as long as they each listen on a different port.

    The sample files in the `platform` directory assume that the port is `7443`.  If you use a different port, also change the port in the `platform.placeholder.variables` property of `application.properties`, and in `secrets/egeria-servers.omsecrets`, before you start the platform.

When the OMAG Server Platform starts up, it displays the `OMAG Server Platform` banner and then details of its configuration.

```text
 Project Egeria - Open Metadata and Governance
    ____   __  ___ ___    ______   _____                                 ____   _         _     ___
   / __ \ /  |/  //   |  / ____/  / ___/ ___   ____ _   __ ___   ____   / _  \ / / __    / /  / _ /__   ____ _  _
  / / / // /|_/ // /| | / / __    \__ \ / _ \ / __/| | / // _ \ / __/  / /_/ // //   |  / _\ / /_ /  | /  _// || |
 / /_/ // /  / // ___ |/ /_/ /   ___/ //  __// /   | |/ //  __// /    /  __ // // /  \ / /_ /  _// / // /  / / / /
 \____//_/  /_//_/  |_|\____/   /____/ \___//_/    |___/ \___//_/    /_/    /_/ \__/\//___//_/   \__//_/  /_/ /_/

 :: Powered by Spring Boot (v3.5.16) ::

14:44:45.390 [main] INFO  o.o.o.p.s.OMAGServerPlatform - Starting OMAGServerPlatform v6.4 using Java 21.0.9
14:44:45.391 [main] INFO  o.o.o.p.s.OMAGServerPlatform - No active profile set, falling back to 1 default profile: "default"
14:44:46.848 [main] INFO  o.s.b.w.e.tomcat.TomcatWebServer - Tomcat initialized with port 7443 (https)
14:44:48.135 [main] INFO  o.o.o.p.s.OMAGServerPlatform - Platform release: version 6.4
14:44:48.135 [main] INFO  o.o.o.p.s.OMAGServerPlatform - Working directory is: /Users/garygeeke/egeria-install/platform
14:44:48.135 [main] INFO  o.o.o.p.s.OMAGServerPlatform - Build time: 2026-12-24T13:57:19.056Z
14:44:48.135 [main] WARN  o.o.o.p.s.OMAGServerPlatform - Option strict.ssl is set to false! Invalid certificates will be accepted for connection!
14:44:48.152 [main] WARN  o.o.o.p.s.OMAGServerPlatform - Java trust store 'javax.net.ssl.trustStore' is null - this is needed by Tomcat - using 'server.ssl.trust-store'
14:44:48.438 [main] INFO  o.s.b.w.e.tomcat.TomcatWebServer - Tomcat started on port 7443 (https) with context path '/'
14:44:48.453 [main] INFO  o.o.o.p.s.OMAGServerPlatform - Started OMAGServerPlatform in 3.344 seconds (process running for 3.711)
Thu Dec 24 14:44:48 GMT 2026 OMAG server platform has no owning organization
Thu Dec 24 14:44:48 GMT 2026 No OMAG servers listed in startup configuration
Thu Dec 24 14:44:48 GMT 2026 OMAG server platform ready for more configuration
```

When you see the `OMAG server platform ready for more configuration` message, the OMAG Server Platform has completed its start-up, and it is ready to use.

If you get an error that the port is in use, check for any applications using the same port and make sure they are each using unique ports.

Try the following command (replace 7443 accordingly if using a non-standard port):

```bash
curl --insecure -X GET https://localhost:7443/open-metadata/platform-services/server-platform/origin
```
Returns
```text
Egeria OMAG Server Platform (version 6.4)
```

This calls the OMAG server platform using a REST API call.  The response `Egeria OMAG Server Platform (version X.x)` means the curl command communicated with a running OMAG Server Platform instance.

