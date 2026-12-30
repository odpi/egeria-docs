<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/content-status/tech-preview.md"

# Trellis

*Trellis* is the home of Egeria's AI applications.  Its [egeria-trellis :material-github:](https://github.com/odpi/egeria-trellis){ target=gh } git repository holds the applications that use large language models (LLMs) and retrieval-augmented generation (RAG) alongside the open metadata ecosystem, together with the libraries they share.

This page is a summary, checked for **Trellis 6.4**, which needs **Egeria 6.4**.  The full guides are in the git repository: see [Finding out more](#finding-out-more).

Egeria is central to each Trellis application.  It is the catalog of record for what the applications discover and create, and it is also the identity provider - you sign in to a Trellis application with your Egeria user identity, and the application calls Egeria as you.  The elements it publishes record you as their owner.  The applications call Egeria through [pyegeria](/concepts/pyegeria).

## The applications

* **[Resource Explorer](/user-interfaces/resource-explorer/overview)** discovers, surveys and catalogs information resources - git repositories, PostgreSQL databases, file systems and datasets on open-data portals - using Egeria as the catalog.  Use it to find and judge data, files or code that are not in your catalog yet, and to publish what is worth keeping.
    * Its surveys run in six stages, from the least costly to the most: *scouting*, *discovery*, *assessment*, *analysis*, *enrichment* and *curate*.  See [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works).
    * Investigations are recorded in Egeria as [projects](/concepts/project) with [working sets](/types/0/0021-Collections) of the resources being explored, and survey results are stored as [survey reports](/concepts/survey-report) and annotations.
    * It can also recover the architecture of the resources it has explored and, once a reviewer has accepted the findings, record it as solution blueprints.
* **Egeria Advisor** is a conversational assistant for people working with Egeria and pyegeria.  Use it to ask questions in plain language.  It answers questions about Egeria's concepts and code, finds examples and definitions, and can carry out actions on your behalf through [Dr.Egeria](/user-interfaces/dr-egeria/overview) commands and reports.  Its answers are tailored to the [perspective](/concepts/perspective) you select, such as developer, data engineer, data steward or governance officer.
* **Trellis Studio** is a web workspace for creating [report specifications](/types/5/0582-Report-Specifications), reports and dashboards in Egeria.  Use it to fill in forms, preview the result and save it, instead of writing the definitions by hand.  It is an early preview that runs only from a clone of the git repository; there is no container image yet.  See the [Trellis Studio README :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/studio/README.md){ target=gh }.

Each application is deployed and run independently of the others.  By default, Resource Explorer and Egeria Advisor use a local [Ollama](https://ollama.com) server for their language models, and a PostgreSQL database with the pgvector extension for their vector collections.  Trellis Studio has no language model of its own; it shows Egeria Advisor's chat beside your work.

## The Analytic Library

The [Analytic Library :material-github:](https://github.com/odpi/egeria-trellis-analytics){ target=gh } (`egeria-trellis-analytics`) is a small Python library of analyses.  Some count or summarize what is already stored, and others are steps in a survey.  Each result says whether something was measured, nothing was found, or it could not be established.

It has its own repository so that the Egeria Portal can use the analytics even where Trellis isn't installed.  You can also add your own analyses, or contribute them back to the project.  See [Extending Resource Explorer](/user-interfaces/resource-explorer/extending).

## Installing Trellis

There are two ways to run Resource Explorer and Egeria Advisor.  Trellis Studio runs only in the second way.  All three need an Egeria 6.4 platform.

* **In containers, beside [Quickstart](/egeria-workspaces/quick-start/overview).**  This is the simplest way.  Start Quickstart, and then the *trellis* optional runtime in Egeria Workspaces.  It runs Resource Explorer at `http://localhost:8810` and Egeria Advisor at `http://localhost:8880`, and you can open them from their tiles in the Egeria Portal.  Follow the [Trellis runtime guide :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/optional-associated-runtimes/trellis/README.md){ target=gh }, which has the settings to fill in and a start command for each kind of machine.
* **From a clone of the git repository.**  Follow [QUICKSTART :material-github:](https://github.com/odpi/egeria-trellis/blob/main/QUICKSTART.md){ target=gh }.  Allow about three hours for everything on a new machine, or ten minutes for Resource Explorer alone if Egeria and Ollama are already running.

A graphics card, or a Mac with Apple silicon, makes the language models much faster.  Without one, an answer can take several minutes to start.  Surveys, publishing and reports are not affected.

!!! attention "Technical preview"
    All of Trellis is a technical preview.  It is changing quickly, its behaviour and the metadata it creates may change from release to release, and the answers produced by the language models are not always accurate.  We are looking for feedback: please tell us what works for you and what does not, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh } or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Finding out more

| Document | What it is for |
|---|---|
| [README :material-github:](https://github.com/odpi/egeria-trellis/blob/main/README.md){ target=gh } | What is in the repository, and how to run each application. |
| [QUICKSTART :material-github:](https://github.com/odpi/egeria-trellis/blob/main/QUICKSTART.md){ target=gh } | From a clone to a running application. |
| [Deploying Trellis with Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/docs/deploying-trellis-with-quickstart.md){ target=gh } | Every setting, the developer setups, and how to check that it works. |
| [Architecture :material-github:](https://github.com/odpi/egeria-trellis/blob/main/docs/trellis-architecture.md){ target=gh } | How the applications and the shared libraries fit together. |
| [Release notes :material-github:](https://github.com/odpi/egeria-trellis/blob/main/RELEASE_NOTES.md){ target=gh } | What is new, the known issues and the upgrade notes. |
| [Resource Explorer user guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/user-guide.md){ target=gh } | Every screen and stage. |
| [Resource Explorer configuration guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/configuration-guide.md){ target=gh } | Installing it, and its settings. |
| [Egeria Advisor user guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/egeria-advisor/docs/user-guide.md){ target=gh } | Asking questions, and running commands and reports. |
| [Egeria Advisor configuration guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/egeria-advisor/docs/configuration-guide.md){ target=gh } | Installing it, and its settings. |
| [Trellis Studio README :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/studio/README.md){ target=gh } | Installing it, and its settings. |

--8<-- "snippets/abbr.md"
