<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Egeria Workspaces

[**Egeria Workspaces**](https://github.com/odpi/egeria-workspaces) offers a preconfigured, containerized Egeria environment that you can quickly download and run.  Once running, Egeria Workspaces has the Egeria Portal (a web page that opens Egeria's [user interfaces](/user-interfaces)), a JupyterLab notebook environment, command line and a Markdown environment for activating Egeria's governance solutions and configuring them to work with your organization's digital resources.  There is also an MCP Server, Apache Web Server, Apache Kafka Event Bus, an Open Lineage Proxy and a PostgreSQL server to play with.

This page was checked for **Egeria Workspaces 6.4**, which runs Egeria 6.4.  The full guide is the [Egeria Workspaces README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/README.md){ target=gh }.

There are two choices of environment provided by Egeria Workspaces: **Quickstart** and **Freshstart**. You can select just one, or run them both together.

![Egeria Workspaces](egeria-workspaces-environments.svg)

If you are new to Egeria and want to find out what it does, you should start with the [Quickstart environment](/egeria-workspaces/quick-start/overview).  If you are already familiar with Egeria and want to use it for your own projects, you should use the [Freshstart environment](/egeria-workspaces/fresh-start/overview).  If you only want to look, use the [public demo](/egeria-workspaces/demo-environment/overview): there is nothing to install.

<div class="video-wrapper">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/igIVACD4b_g" title="YouTube video player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

## What is included?

The diagram below outlines what to expect in a Egeria Workspaces environment.  The components in blue are part of the basic Egeria environment that are started with either Quickstart and/or Freshstart.

![What is included](egeria-workspaces.svg)

There are also a number of containerized environments that you may wish to connect to Egeria.  These are the components in green.  They can be started with additional commands to expand the technologies working with the open metadata ecosystem.  For example:

* Apache Airflow and Marquez
* Apache Atlas,
* Apache Superset
* Unity Catalog
* Delta Lake, Apache Spark, Hive Metastore and Minio
* Milvus
* MLFlow
* Ollama
* Dagster and Prefect
* DataHub
* NATS
* DuckDB
* DataKitchen's TestGen
* Arize Phoenix
* [Resource Explorer](/user-interfaces/resource-explorer/overview) and Egeria Advisor (the [Trellis](/concepts/trellis) AI applications, technical preview)

The [optional runtimes README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/optional-associated-runtimes/README.md){ target=gh } says what each one is for and how to start it.

As you activate [Egeria's solutions](/egeria-solutions), the associated runtimes are connected to Egeria.

In addition, Egeria servers are automatically configured and started.  This gives you:

* A [View Server](/concepts/view-server) providing the [REST APIs](/services/omvs) for accessing Egeria's services.
* A [Metadata Access Store](/concepts/metadata-access-store) providing the metadata repository services backed by [PostgreSQL storage :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/repository-services-connectors/open-metadata-collection-store-connectors/postgres-repository-connector/README.md){ target=gh }.
* An [Integration Daemon](/concepts/integration-daemon) for running the integration connectors that synchronize metadata with different tools and runtimes.
* An [Engine Host](/concepts/engine-host) for running governance services both on the open metadata and the connected tools and runtimes.

![What is inside](egeria-workspaces-exposed.svg)

## Quickstart vs Freshstart

The table below summarizes the differences between the Quickstart and Freshstart environments.

| Content       | Quickstart                                       | Freshstart                                       |
|---------------|--------------------------------------------------|--------------------------------------------------|
| Use it for    | Learning Egeria, with sample data                | Starting your own catalog, with no sample data   |
|               |                                                  |                                                  |
| Egeria Portal | https://localhost:8843                           | https://localhost:7843                           |
|               |                                                  |                                                  |
| Signing in    | Pick a persona                                   | An account that you create for each person       |
|               |                                                  |                                                  |
| UserDirectory | coco-user-directory.omsecrets                    | egeria-user-directory.omsecrets                  |
|               |                                                  |                                                  |
| Platform port | 9443                                             | 8443                                             |
|               |                                                  |                                                  |
| Content Packs | CoreContentPack.omarchive                        | CoreContentPack.omarchive                        |
| loaded at     | OrganizationInsightContentPack.omarchive         | OrganizationInsightContentPack.omarchive         |
| startup       | EgeriaContentPack.omarchive                      | EgeriaContentPack.omarchive                      |
|               | FilesContentPack.omarchive                       | FilesContentPack.omarchive                       |
|               | PostgresContentPack.omarchive                    | PostgresContentPack.omarchive                    |
|               | MSSQLContentPack.omarchive                       | MSSQLContentPack.omarchive                       |
|               | OracleContentPack.omarchive                      | OracleContentPack.omarchive                      |
|               | DB2LUWContentPack.omarchive                      | DB2LUWContentPack.omarchive                      |
|               | DuckDBContentPack.omarchive                      | DuckDBContentPack.omarchive                      |
|               | OpenLineageContentPack.omarchive                 | OpenLineageContentPack.omarchive                 |
|               | BitolContentPack.omarchive                       | BitolContentPack.omarchive                       |
|               | DCATContentPack.omarchive                        | DCATContentPack.omarchive                        |
|               | OpenMetadataDigitalProductsContentPack.omarchive | OpenMetadataDigitalProductsContentPack.omarchive |
|               | APIsContentPack.omarchive                        | APIsContentPack.omarchive                        |
|               | UnityCatalogContentPack.omarchive                | UnityCatalogContentPack.omarchive                |
|               | ApacheKafkaContentPack.omarchive                 | ApacheKafkaContentPack.omarchive                 |
|               | CocoComboArchive.omarchive                       |                                                  |
|               | CocoTypesArchive.omarchive                       |                                                  |
|               | SimpleCatalog.omarchive                          |                                                  |

The portal in Quickstart also has *Data Mesh*, *Query*, *Local Dashboards* and *My Egeria*, which the portal in Freshstart does not.

## Running on Kubernetes or OpenShift

New in 6.4, Helm charts install the Egeria platform and the portal, with the content of either Quickstart or Freshstart.  Resource Explorer can be added.  Start with the [Helm charts README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/charts/README.md){ target=gh }.

--8<-- "snippets/abbr.md"
