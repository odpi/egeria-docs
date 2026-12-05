<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->


At the top of the distribution is a Docker script (called `Dockerfile`) that converts the distribution into a container image for running in a cloud environment.  If Egeria is to run in a cloud environment then this script is run after you have customized the content of the distribution.  This customization may involve adding connector implementations and, if it is for production use, stripping out the examples, samples and libraries that you do not need.  The `dist` directory holds the start-up script for the container image.  The `odpi/egeria-platform` container image published by the Egeria project is built with this script.

The `assembly` directory contains the real content of the distribution.  This is where the content packs, connectors, sample configuration and runtime libraries are located.  It is organized into three parts:

* The `platform` directory includes all the files needed to run the platform.  This is the directory that the `Dockerfile` copies into the container image, as `/deployments`.
* The `etc` directory has additional files and utilities that can be helpful when running the platform: a sample `logback.xml` file for [debug logging](/guides/admin/configuring-the-omag-server-platform/#logging), and the `component-id-report` utility in `etc/reports`, which lists the component identifiers that Egeria's components use in their audit log messages.
* The `opt` directory has samples and other useful content that can be helpful when experimenting with Egeria: the `sample-data` used by the education material, and the `http-client-collections` of JetBrains HTTP Client scripts that call Egeria's REST APIs.

Each directory has a `README.md` file that describes its content.  To run the platform, change to the `platform` directory and follow the instructions in its `README.md`.

### The platform directory

| Name | Content |
|---|---|
| `omag-server-platform-{release}.jar` | The [OMAG Server Platform](/concepts/omag-server-platform). |
| `application.properties` | The platform's settings - see [Configuring the OMAG Server Platform](/guides/admin/configuring-the-omag-server-platform). |
| `keystore.p12` and `truststore.p12` | The example certificates for [transport level security](/guides/admin/omag-server-platform-transport-level-security). |
| `omag-server-platform-{release}.cdx.json` | The platform's software bill of materials in CycloneDX format (from release 6.3). |
| `lib` | The [connectors](/connectors) supplied with Egeria. |
| `extra` | Where you add the jar files for connectors from other repositories, including your own, along with the libraries they need. |
| `content-packs` | The [content packs](/content-packs) - see below. |
| `data` | The files that the platform writes while it runs.  `data/servers` holds the configuration documents of the sample servers - see below. |
| `secrets` | The sample [secrets stores](/concepts/secrets-store-connector).  The platform's `application.properties` uses the user directory in `coco-user-directory.omsecrets`, which holds the accounts of the [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) personas. |
| `landing-area` | Files copied here are catalogued by the `integration-daemon` server. |
| `loading-bay` | Files to make available to the platform.  For example, the integration connectors for [Bitol](/content-packs/bitol-content-pack/overview) and [DCAT](/content-packs/dcat-content-pack/overview) catalog the documents placed in `loading-bay/bitol` and `loading-bay/dcat`. |
| `distribution-hub` | Files that the platform writes for people and other tools to pick up, such as the Bitol documents in `distribution-hub/bitol` and the DCAT catalog in `distribution-hub/dcat-catalog`. |
| `logs` | Log files, such as the security log in `logs/security` and the Open Lineage events in `logs/openlineage`. |

### Content Packs

The content packs are located in the `platform/content-packs` directory.  They include:

* [Core Content Pack](/content-packs/core-content-pack/overview) that provides metadata to configure and call the connectors included in the distribution.
* [Open Metadata Types Content Pack](/content-packs/types-content-pack/overview) that provides the definitions of the [Open Metadata Types](/types).
* [Coco Pharmaceuticals Sample Metadata](/content-packs/coco-content-pack/overview) that provides metadata that drives the [Coco Pharmaceuticals scenarios](/practices/coco-pharmaceuticals).
* [Simple Catalog Content Pack](/content-packs/simple-content-pack/overview) that provides a simple asset catalog showing how databases, APIs and Events can be catalogued and linked together with a glossary term.
* The technology content packs, such as those for files, PostgreSQL, Apache Kafka and Open Lineage, that configure the connectors for each technology.

Each content pack is described in the [Content Pack Catalog](/content-packs).

### Sample Configurations

The `platform/data/servers` directory contains the configuration for six Egeria servers (called [OMAG Servers](/concepts/omag-server)) that all run on a single instance of Egeria's platform (called the [OMAG Server Platform](/concepts/omag-server-platform)).  Server configuration defines which of Egeria's services are active, which in turn defines the types of connectors that can run.  The sample configurations are sufficient to run most Egeria use cases.  Adding additional servers is often needed just to scale the deployment.

The servers are:

* **simple-metadata-store** is a [Metadata Access Store](/concepts/metadata-access-store/) that provides REST APIs for retrieving and maintaining open metadata.  This server is set up to use a repository that keeps its metadata in memory.  It loads the [Simple Catalog Content Pack](/content-packs/simple-content-pack/overview).  This means that each time the server is restarted, it starts with just the content of the Simple Catalog Content Pack in its repository.

The `simple-metadata-store` server is not configured to use Apache Kafka and so it does not produce events when metadata is changed.  The next set of servers make use of Apache Kafka to both send and receive events.  The Apache Kafka broker should be listening at `localhost:9092`.

* **active-metadata-store** is a [Metadata Access Store](/concepts/metadata-access-store/) that supports both REST APIs for retrieving and maintaining open metadata along with event notifications each time there is change in the metadata.  It also keeps its metadata in memory.  Each time it starts, it loads the Core Content Pack, most of the technology content packs, the Coco Pharmaceuticals sample metadata and the Simple Catalog Content Pack.

* **integration-daemon** is an [Integration Daemon](/concepts/integration-daemon) that runs the integration connectors that catalog metadata from third party technologies, such as the files in the `landing-area` directory.  The integration connectors are configured in active-metadata-store, through the default [integration group](/concepts/integration-group) and the integration groups for each technology.

* **nanny-daemon** is a second [Integration Daemon](/concepts/integration-daemon).  It runs the [nanny connectors](/connectors/#nanny-connectors), which monitor the open metadata ecosystem itself and build analytics and new definitions from what they observe.

* **engine-host** is an [Engine Host](/concepts/engine-host) that runs the [governance engines](/concepts/governance-engine) used to create and manage metadata.  The configuration of these governance engines is found in active-metadata-store.

The final server provides the services for Egeria's user interfaces and its Python capabilities built around [pyegeria](/concepts/pyegeria).

* **view-server** is a [View Server](/concepts/view-server) that calls active-metadata-store to send and retrieve metadata from its repository.  Its services are designed to support calls from non-Java environments such as Python and JavaScript.

These servers call one another as follows:

```mermaid
flowchart TB
    clients["User interfaces, pyegeria<br/>and other clients"]
    subgraph platform["OMAG Server Platform"]
        view["view-server"]
        active["active-metadata-store<br/>(in memory)"]
        idaemon["integration-daemon"]
        nanny["nanny-daemon"]
        engine["engine-host"]
        simple["simple-metadata-store<br/>(in memory)"]
    end
    kafka[("Apache Kafka<br/>localhost:9092")]
    clients -- "REST API" --> view
    view --> active
    idaemon --> active
    nanny --> active
    engine --> active
    active -- "events" --> kafka
    active -. "optional cohort" .-> simple
```

The `platform/data/servers` directory also has JetBrains HTTP Client scripts that change the sample configuration.  `BuildDefaultConfigs.http` recreates the six configurations.  `AddPostgreSQLRepository.http` and `AddInMemoryRepository.http` switch a metadata access store between a PostgreSQL repository and the in-memory repository.  `AddCocoMetadata.http` loads the Coco Pharmaceuticals sample metadata into active-metadata-store and adds a governance engine for clinical trials to engine-host, and `ConnectCohort.http` connects simple-metadata-store and active-metadata-store in a [cohort](/concepts/cohort-member).  The `README.md` in this directory describes each script.
