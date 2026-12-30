<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Running Resource Explorer

This page describes how to get [Resource Explorer](/user-interfaces/resource-explorer/overview) running, and what it needs from Egeria.  It is a summary, checked for **Trellis 6.4**.  The full guides have the steps and every setting: see [Deploying Trellis with the Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/docs/deploying-trellis-with-quickstart.md){ target=gh } and the [Resource Explorer configuration guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/configuration-guide.md){ target=gh }.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Ways to run it

### With Egeria Workspaces

Resource Explorer runs as part of the *trellis* optional runtime of [Egeria Workspaces](/egeria-workspaces), alongside the Quickstart environment.  The runtime starts Resource Explorer's web server, on port 8810, and its background worker in containers.  Its [README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/optional-associated-runtimes/trellis/README.md){ target=gh } has the settings to fill in and the command for your kind of machine.

The [Quickstart](/egeria-workspaces/quick-start/overview) portal has a tile that opens Resource Explorer.  Once single sign-on is set up between the two, the tile signs you in as the person who is signed in to the portal.  Without it, Resource Explorer asks you to sign in.

### From the git repository

Resource Explorer is one of the [Trellis](/concepts/trellis) applications in the [egeria-trellis :material-github:](https://github.com/odpi/egeria-trellis){ target=gh } git repository.  Clone it and follow its [QUICKSTART :material-github:](https://github.com/odpi/egeria-trellis/blob/main/QUICKSTART.md){ target=gh }, which takes you from a fresh clone to a running application.  You still need a running Egeria platform.

## What it needs

* **An Egeria platform, release 6.4.**  If you are on Egeria 6.3, upgrade Egeria first.  Egeria is the shared catalog that Resource Explorer publishes to, and also its identity provider: there is no separate Resource Explorer account, so without Egeria nobody can sign in.
* **PostgreSQL with the pgvector extension.**  Resource Explorer keeps its working state, such as survey results and decisions not yet published, and its search index in PostgreSQL.  By default it shares the PostgreSQL that the other Trellis applications use.
* **A language-model server.**  By default this is a local [Ollama](https://ollama.com) server.  Hosted models can be configured instead.  Without a graphics card, an answer in chat can take several minutes to start; surveys and publishing are not affected.
* **A GitHub token,** if you will survey GitHub repositories.  Without one, a single survey can use up GitHub's hourly limit.

If you are upgrading from Trellis 6.3, read the [upgrade notes :material-github:](https://github.com/odpi/egeria-trellis/blob/main/RELEASE_NOTES.md#upgrade-notes){ target=gh } first.

## Identities

**People sign in with their own Egeria user identity.**  A person signs in with their Egeria user id and password, or arrives already signed in from the portal.  The password is used once, to get a token from Egeria, and is not stored.  What that person publishes is written as them, so Egeria's own records show who did what, and Egeria's own security decides what they may see and change.  A session lasts as long as Egeria's token, about an hour, and ends when the Egeria platform restarts.

**Resource Explorer also has a service account of its own,** an Egeria account set up for Resource Explorer and never used by a person.  It does the work that no person is present for:

* scheduled runs, which it makes on behalf of the person who set the schedule, who must be allowed to publish the resource;
* surveys that Egeria starts on Resource Explorer's engine host (see below);
* keeping the reference lists that Resource Explorer relies on present in Egeria, such as the list of [valid values](/concepts/valid-value-definition) for investigation purposes and the [data classes](/concepts/data-class) it matches against.  It only adds what is missing: it never changes or deletes an entry.

A run that you start publishes its results as you.  If your sign-in has ended by the time the run finishes, nothing is published, and the run tells you to press **Publish**.

**Curators and administrators** are people in two security groups in Egeria, `ResourceExplorerCurators` and `ResourceExplorerAdmins`.  Everyone else is a user.  The role is read when a person signs in.  Who can use the **Admin** panel described below is set separately, in Resource Explorer's configuration.

## Surveys on Egeria's engine host

Resource Explorer's worker can act as an [engine host](/concepts/engine-host) for Egeria.  Egeria then sees Resource Explorer as a [survey action engine](/concepts/survey-action-engine), and an [engine action](/concepts/engine-action) that Egeria creates for it is run by Resource Explorer, which reports the result back to Egeria as a native engine host does.

This is off unless an administrator turns it on.  The engine must also be declared in Egeria.  By default, Resource Explorer does that for itself, and **Admin > Reconcile > Repair** can do it too.  The engine host works as Resource Explorer's service account, and records who asked for each action.

## Governance zones and who may publish

Normally, Resource Explorer adds no [governance zone](/concepts/governance-zone) to what you publish, unless your deployment configures one.

What a person may publish follows Egeria's own security.  Resource Explorer checks before it writes.  An item that is not permitted says so, with the reason, and the rest of the publish goes on.  See [governance zoning](/features/governance-zoning/overview) for how zones control who can see and change what.

## Administration inside the app

The **Admin** panel has four areas:

* **Configure:** annotation types, groups, repository discovery sources, the question catalog, API fetch addresses, value-profile settings and Egeria's mounts, which are the folders that Egeria can read.
* **Reconcile:** bringing Resource Explorer and Egeria back into line: alignment, links, the publish queue and repairs.
* **Observe:** background work, the analytic steps that are installed, the feedback people have given, and the logs.
* **Open data:** the open-data portals that people can search, and their datasets.

## The command line

Resource Explorer also has a command line, `resource-explorer`.  For example, `resource-explorer web` starts the web server.  The user guide describes the others.

!!! info "Further information"
    The guides in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis){ target=gh }:

    * [Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/QUICKSTART.md){ target=gh } - from a fresh clone to a running application.
    * [Deploying Trellis with the Quickstart :material-github:](https://github.com/odpi/egeria-trellis/blob/main/docs/deploying-trellis-with-quickstart.md){ target=gh } - the trellis optional runtime, and developer set-ups on a Mac or Linux.
    * [Resource Explorer configuration guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/configuration-guide.md){ target=gh } - every setting, identities and zones.
    * [Resource Explorer user guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/user-guide.md){ target=gh } - the screen, and the command line.

--8<-- "snippets/abbr.md"
