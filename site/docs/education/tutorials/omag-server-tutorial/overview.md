<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# OMAG Server Platform Tutorial

The [Open Metadata and Governance (OMAG) Server Platform](/concepts/omag-server-platform) is a flexible server platform that can run different types of [OMAG Servers](/concepts/omag-server).  These servers support the open metadata and governance services needed to run the open metadata ecosystem.

## Objectives

At the end of this tutorial you will be able to perform the following tasks.

* Starting the OMAG Server Platform
* Log on to the platform.
* Configure open metadata and governance services in two *OMAG Servers*: a [metadata access store](/concepts/metadata-access-store) and a [view server](/concepts/view-server).
* Start up the configured servers.
* Make calls to the running services.
* Shutdown the servers.
* Remove the configuration for the OMAG servers.
* Shutdown the platform.
  
## Prerequisite Tasks

* [Download and build Egeria](/education/tutorials/building-egeria-tutorial/overview)

The commands in this tutorial use `curl` and were tested with release 6.4.  Follow the tasks in order, using the same command window for all of the `curl` commands so that your logon is remembered.

## Tutorial Tasks

??? education "Starting the OMAG Server Platform"
    --8<-- "snippets/tasks/task-starting-omag-server-platform-from-jar.md"
    --8<-- "snippets/tasks/task-understanding-rest-apis.md"

??? education "Creating Configuration Documents"
    --8<-- "snippets/tasks/task-creating-configuration-documents.md"

??? education "Activating the OMAG Servers in the OMAG Server Platform"
    --8<-- "snippets/tasks/task-starting-omag-server.md"

??? education "Calling the Open Metadata and Governance APIs"
    --8<-- "snippets/tasks/task-calling-omag-apis.md"
 
??? education "Shutting down the servers"
    --8<-- "snippets/tasks/task-stopping-omag-server.md"
    
??? education "Deleting the servers' configuration"
    --8<-- "snippets/tasks/task-deleting-omag-server.md"

??? education "Shutting down the platform"
    --8<-- "snippets/tasks/task-stopping-omag-server-platform.md"
    

## Digging Deeper

* [Running the Egeria samples](/education/tutorials/running-samples-tutorial) to understand more about the different Egeria APIs.
* [Calling the OMAG Clients from Java](/education/tutorials/omag-client-tutorial) to understand how to call Egeria APIs from your code.
* [Running the Open Metadata Conformance Suite](/guides/cts) to understand how a technology/software product can demonstrate its conformance to the Egeria standards.

--8<-- "snippets/abbr.md"