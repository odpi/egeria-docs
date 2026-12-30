<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Resource Explorer

**Resource Explorer** lets you look at resources that are not yet in the catalog, such as open data, databases, file systems and code repositories, and find out what they hold and whether they are useful to you.  You then publish into Egeria only what proves worth keeping.

This page is a summary, checked for **Trellis 6.4**, which needs **Egeria 6.4**.  The full guide is the [Resource Explorer user guide :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/user-guide.md){ target=gh }.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Why look before you catalog

A catalog is built for a purpose, and then the organization moves on: new priorities, new platforms, acquisitions.  If everything is put into the catalog "just in case", it fills with noise and stale entries, and people stop trusting it.

Resource Explorer separates *looking at* a resource from *cataloging* it.  You can survey a database, a folder or a repository, read what the surveys found, and decide what is worth keeping.  Most resources can be set aside after a cheap first look.  Only those worth it go further, and only what you choose is published.

## What Resource Explorer does

Resource Explorer does three things:

* **It looks without cataloging.**  You can survey a resource without cataloging its details first.  Your questions decide which surveys and analyses run, from cheap and broad to slow and deep.
* **It shows the evidence behind every answer.**  Each answer shows the measurement it came from, so you can check it rather than trust it.
* **It records decisions, and publishes them as you.**  What you decide about a resource, and why, is recorded.  When you publish, it goes into Egeria under your own user identity.

## Where you start

Resource Explorer opens on **Home**, which lists your resources.  **Needs you**, at the top, groups them by what to do next, such as *Review*, *Survey again* or *Publish*.  Each resource has one line that says why it is there, and one button that does it.  From Home you can also add a resource, or check whether one has changed since its last survey.

## What it can look at

Resource Explorer works with four kinds of resource:

* **Git repositories**, such as an open-source project you are thinking of adopting.
* **PostgreSQL databases**: their schemas, tables and columns, and the data in them.
* **File systems**: a folder and the files beneath it.
* **Datasets on open-data portals**, found by searching a portal and imported for a closer look.

## Who it is for

Different people come to Resource Explorer with different first questions:

| Who | Their first question | Start with |
|---|---|---|
| **Researchers, scientists, engineers and analysts** looking for data and code that already exist | What open data, file systems, databases and repositories are there, and which are useful for my work? | [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) and the [Example scenarios](/user-interfaces/resource-explorer/scenarios) |
| **Data stewards and curators** new to a set of data | What is here, what matters, and what is worth cataloging? | [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) and the [Example scenarios](/user-interfaces/resource-explorer/scenarios) |
| **Data engineers, platform owners and database administrators**, and also security practitioners and architects | What is this source, how is it built, what depends on it, and is it safe? | [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) and the [Example scenarios](/user-interfaces/resource-explorer/scenarios) |
| **Egeria administrators** installing it | What does it need, how does it sign people in, and what does it write as whom? | [Running Resource Explorer](/user-interfaces/resource-explorer/running) |
| **Egeria developers** extending it with analyses, questions or surveys | How do I add a check without changing Resource Explorer? | [Extending Resource Explorer](/user-interfaces/resource-explorer/extending) |

On the screen these interests appear as [perspectives](/concepts/perspective), which filter the questions.  A perspective is not a job title, and one person may use several.

## Three promises

Resource Explorer keeps three promises on every screen:

* **Your decisions reach Egeria only when you publish them.**  Survey results depend on what runs the survey: a survey that Egeria runs writes its results to Egeria as it runs; a Resource Explorer survey on a resource linked to a project in Egeria publishes its results when it finishes, and the run dialog tells you so before you confirm; any other Resource Explorer survey keeps its results in Resource Explorer until you publish them.  [Publishing to Egeria](/user-interfaces/resource-explorer/how-it-works#publishing-to-egeria) has the details.
* **"Nothing found" is never shown as "not looked at".**  One means that somebody measured and there was nothing.  The other means that nobody has looked yet.
* **Every answer shows where it came from.**

## How it fits with Egeria

Egeria is the shared catalog, and it is also the identity provider.  You sign in to Resource Explorer with your Egeria user identity, and it reads from and writes to Egeria as you.  An investigation that you publish, or connect to a project that is already in Egeria, is recorded there as a [project](/concepts/project), the resources it covers as a [collection](/concepts/collection), and survey results as [survey reports](/concepts/survey-report) with their annotations.

While you explore, Resource Explorer keeps its working results in its own store.  That store is not a second catalog: Egeria holds what you publish.  It does hold your choices, notes and journal entries until you publish them, so it is worth backing up.

Resource Explorer is one of the [Trellis](/concepts/trellis) applications, Egeria's applications that use large language models alongside open metadata.

## Resource Explorer and Resource Locator

Resource Explorer and [Resource Locator](/user-interfaces/resource-locator/overview) are two sides of the same activity.  Resource Explorer is for exploring: it surveys resources that are not yet in the catalog, helps you find what is useful, and publishes what is worth keeping.  Resource Locator is for finding and understanding the resources that are already in the catalog.  The work lists that you publish from Resource Explorer appear in Resource Locator too.

## Try it

<!-- TODO on release day: check that Resource Explorer 6.4 is on the public demo environment. -->
* **The public demo environment.**  Resource Explorer can be tried on the public Egeria demo environment, with nothing to install.  [Try Egeria](/try-egeria/overview) describes how to reach it.  It is shared, and its Egeria data is reset every day, so do not keep work there that you need.
* **Egeria Workspaces.**  Resource Explorer runs as an optional runtime of [Egeria Workspaces](/egeria-workspaces), opened from the portal with single sign-on.  [Running Resource Explorer](/user-interfaces/resource-explorer/running) describes this, and the other ways to run it.

!!! info "Further information"
    * [Trellis](/concepts/trellis) - the family of applications that Resource Explorer belongs to.
    * [Resource Locator](/user-interfaces/resource-locator/overview) - finding and understanding the resources in the catalog.
    * [Resource Explorer tutorial :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/tutorial/README.md){ target=gh } - learn it one step at a time.
    * [Trellis release notes :material-github:](https://github.com/odpi/egeria-trellis/blob/main/RELEASE_NOTES.md){ target=gh } - what is new in 6.4, and the known issues.
    * [egeria-trellis git repository :material-github:](https://github.com/odpi/egeria-trellis){ target=gh } - the source code and its documentation.

--8<-- "snippets/abbr.md"
