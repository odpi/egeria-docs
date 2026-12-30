<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# The Egeria User Interfaces

Most metadata is created and used through the tools and platforms (third party technologies) that are integrated into the open metadata ecosystem.  These third party technologies have user interfaces that display the metadata stored in their own repositories.

Egeria adds the following specialized user interfaces that view metadata across the open metadata ecosystem, irrespective of which technology originated it, or where it is stored.  They also allow your to create the descriptive metadata that provides the business context to your metadata.


| User Interface Name                                              | Description                                                                                                                                                                                                  |
|------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [Egeria Explorer](/user-interfaces/egeria-explorer/overview)     | A web-based browser for searching, viewing and navigating through your open metadata.                                                                                                                        |  
| [Lineage Explorer](/user-interfaces/lineage-explorer/overview)   | A web-based browser for exploring lineage graphs at different levels of detail.                                                                                                                              |  
| [Data Mesh](/user-interfaces/data-mesh/overview)                 | A web-based graph of your digital products and the dependencies between them, highlighting the products that take part in an information supply chain.                                                       |  
| [Resource Locator](/user-interfaces/resource-locator/overview) | A web-based catalog for people looking for resources: search and browse tables, files, reports, APIs and products, see what each one is, and add tags, notes and build a list of resources for your project. |  
| [Resource Explorer](/user-interfaces/resource-explorer/overview) | A web-based tool for researchers, engineers and curators: look at resources that are not yet in the catalog, such as open data, file systems and repositories, find out what they hold, and publish into Egeria what proves worth keeping. |
| [The Catalog](/user-interfaces/the-catalog/overview)             | A web-based browser for searching, viewing and navigating through your inventories of infrastructure assets, data assets, APIs and processes, with their glossary terms, technology types and survey reports. |  
| [Egeria Operations](/user-interfaces/egeria-operations/overview) | A web-based browser for viewing the status of servers, connectors, governance engines and engine actions.  It is possible to issue simple commands such as refresh/restart/cancel                            |  
| [Egeria Audit](/user-interfaces/egeria-audit/overview)           | A web-based browser for viewing exceptions, certifications,  licenses and users.  It is possible to updatethe status of a user and reset their password.                                                     |  
| [Dr.Egeria](/user-interfaces/dr-egeria/overview)                 | A markdown processor that can be used to create, update and delete open metadata and to create reports.                                                                                                      |  
| [Hey Egeria](/user-interfaces/hey-egeria/overview)               | Command line services and visualizations for technical and data professionals working with the open metadata ecosystem or managing Egeria's infrastructure.                                                  |  
| [My Egeria](/user-interfaces/my-egeria/overview)                 | Interactive user interface for nagivating collections of open metadata and performing multi-step tasks.                                                                                                      |  
| [Mermaid Diagrams](/user-interfaces/mermaid/overview)             | Markdown based diagrams showing collections of linked metadata elements that can be rendered in a JavaScript display such as Jupyter Notebooks and drawio diagrams.                                          |  

Egeria also has a portal that provide simple access to the different user interfaces.


These user interfaces are under constant development, and it is worthwhile to keep engaged with the community members that are developing them.

Egeria also integrates with other popular user technologies to provide a comprehensive metadata management experience.  These are described in the following sections.

## User Perspectives

--8<-- "snippets/work-in-progress.md"

### Subject Matter Experts (SMEs)

If you are a subject matter expert asked to create some definitions (such as glossary terms, data standards, ...) or to capture the results of some research you are doing, Egeria provides a number of tools to help you do this.  These tools are built on open standard formats such as Markdown and HTML.  They work with files, so you can edit them using your favourite editor, share your work with colleagues for review and feedback and backup your files to a tool such as GitHub for safe-keeping and audit.  When the content is ready, it can be loaded into open metadata, linked to other information, queried using different report styles and published to a website. 

#### Dr.Egeria 

Dr.Egeria validates and processes markdown documents that include Dr.Egeria commands to maintain and query the open metadata in Egeria.  The queries generate reports in a variety of formats including Markdown and HTML.

![DR.Egeria components](dr-egeria-ui.svg)

[More information on Dr.Egeria](/user-interfaces/dr-egeria/overview)


#### Egeria's Webserver

[Egeria Workspaces](/egeria-workspaces) includes a webserver in both the [quickstart](/egeria-workspaces/quick-start/overview) and [freshstart](/egeria-workspaces/fresh-start/overview) environments.  This webserver can publish HTML reports generated by **Dr.Egeria** as a website to share information with other people.

![Egeria Webserver](egeria-webserver-ui.svg)

#### Apache SuperSet dashboards

[Apache SuperSet](https://superset.apache.org/) is an open source dashboard and reporting tool.  It reads data from relational databases.

[Egeria Workspaces](/egeria-workspaces) includes an additional option to run Apache SuperSet in a Docker container.   Egeria's Digital Product Catalog supports subscriptions that delivers product data (including Egeria insights) to PostgreSQL databases.  This includes, of course, databases stored in the PostgreSQL server managed by the Egeria Workspaces.

With the technology managed by Egeria Workspaces, you to create dashboards and reports that can be used to explore the open metadata insights from Egeria along with other digital product data. 

![Apache SuperSet](super-set-dashboard-ui.svg)

### Data Engineers and Data Scientists

### DevOps and Operations Engineers



### Software Developers

#### Connector Developers

#### Python Developers

#### Egeria Contributors



--8<-- "snippets/abbr.md"