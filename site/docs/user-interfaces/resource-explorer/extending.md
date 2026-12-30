<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Extending Resource Explorer

Much of what [Resource Explorer](/user-interfaces/resource-explorer/overview) can find out, and how it presents it, can be added to or changed without changing Resource Explorer's own code.  This page describes what you can add, how, and where each addition shows up.  It is a summary, checked for **Trellis 6.4**.  The full guide for adding an analysis is [What a library step declares :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/extending-with-analyses.md){ target=gh }, and there is a [tutorial :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/trellis-analytics/docs/TUTORIAL-ADD-AN-ANALYTIC-STEP-2026-10-30.md){ target=gh } to start with.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## What you can add

| You add | How | Where it appears |
|---|---|---|
| **An analysis** | A small Python package that declares what it measures.  Installing the package registers it. | On the **Survey & Results** tab of its stage, in the answers to the questions it serves, in chat answers that cite its results, and in Curate, where you choose for each result whether it goes to Egeria or stays in Resource Explorer. |
| **A question** | A row in the question catalog, or **+ Add question** under **Admin > Configure > Question Catalog**. | On its stage's **Questions** tab, ordered by purpose. |
| **A survey definition** | A Dr.Egeria document that names the steps to run and where each runs. | Among the surveys on the resource's **Survey & Results** tab. |
| **A perspective or a purpose** | A value in a valid-value list in Egeria. | Perspectives in the filter on the questions; purposes on investigations, where they order the questions. |
| **A setting** | **Admin > Configure**: annotation types, groups, API fetch addresses, value-profile settings and Egeria's mounts (the folders that Egeria can read), among others. | In the words and thresholds that the answers use. |

[How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) explains questions, analyses, surveys, stages and perspectives.

## An analysis

An *analysis* added this way is a small Python package, called a *library step*.  It reads what Resource Explorer has already stored about a resource and returns one result for each thing that it measured, such as one for each table.

The package's *manifest* says what the step reads and what it measures.  Its *declaration* says what each result means:

* each measure, with its unit and the time it was measured;
* the sentence to show for each kind of absence, so that "nothing found" never looks like "could not look";
* which questions it answers, so that chat can use its results;
* how confident it is;
* optionally, the type of annotation its measures are written as when they are published to Egeria.

**Installing the package registers the step.**  There is no registration call and no configuration file to edit: Resource Explorer finds the step through a Python entry point when it starts, so restart it after you install a package.  If a package cannot be loaded, its analysis reads **not available**, with the reason, and the other steps still work.  **Admin > Observe > Analytic steps** lists the steps that loaded and any that did not.

Library steps work on databases and file systems, and not yet on repositories.  A step only reads, through read-only methods; it is given no SQL, no password and no Egeria identity.  It runs inside Resource Explorer, so install only steps that you would trust to run as Resource Explorer itself.

Where an administrator has set this up, a governance action in Egeria can also start a step, and its results appear in Egeria as a [survey report](/concepts/survey-report).

Results from a step that you add stay in Resource Explorer until you choose **Goes to Egeria** for them in Curate.

### The Analytic Library

The [egeria-trellis-analytics :material-github:](https://github.com/odpi/egeria-trellis-analytics#readme){ target=gh } repository holds the *Analytic Library*: what a step is built from, and analyses that are ready to use.  It has its own repository so that other tools, such as the Egeria Portal, can use the analytics even where Trellis is not installed.  Resource Explorer installs it for you.

The example steps to copy are in the egeria-trellis repository, with the tutorial.  Your own step can stay in a package of your own.  If you think that it would be useful to others, raise an issue in the egeria-trellis-analytics repository to discuss contributing it.

## A question

A question is a row in the question catalog.  The row names:

* the question's stage;
* the kinds of resource it applies to;
* the purposes and perspectives it serves;
* the analysis that answers it.

A new question appears on its stage's **Questions** tab, ordered by purpose.  Its identifier never changes afterwards, even if its wording does, because past answers refer to it.  Administrators can browse the catalog, add a question and retire one under **Admin > Configure > Question Catalog**.

## A survey definition

A *survey definition* says which steps make up a survey, in what order, and where each one runs: in Resource Explorer, or in Egeria.  It is a [governance action process](/concepts/governance-action-process) in Egeria, written as a [Dr.Egeria](/user-interfaces/dr-egeria/overview) document.  Resource Explorer never writes a survey definition: it reads one that is already in Egeria, runs the steps that are tagged for it, and publishes the results as a [survey report](/concepts/survey-report).

## Perspectives and purposes

Perspectives and purposes are lists of [valid values](/concepts/valid-value-definition) held in Egeria, so everyone using the same Egeria sees the same choices.

* **Perspectives** drive the filter on the questions.  A question names the [perspectives](/concepts/perspective) that care about it.
* **Purposes** are chosen for an investigation, and order the questions.  The list is a suggestion, not a rule: a purpose that is not in the list is kept as it was typed, and marked as not in the list.

!!! info "Further information"
    The reference documentation in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis){ target=gh }:

    * [Your first analysis :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/trellis-analytics/docs/TUTORIAL-ADD-AN-ANALYTIC-STEP-2026-10-30.md){ target=gh } - a tutorial that adds one working step, from a copy of an example to a result on screen.
    * [What a library step declares :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/extending-with-analyses.md){ target=gh } - every field a step can declare, and what Resource Explorer does with it.
    * [Survey definitions :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/survey-definitions.md){ target=gh } - how to write one.
    * [Extending Resource Explorer :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/extending-resource-explorer.md){ target=gh } - changing Resource Explorer's own built-in analyses, questions and annotation types.
    * [egeria-trellis-analytics :material-github:](https://github.com/odpi/egeria-trellis-analytics#readme){ target=gh } - the Analytic Library, and its guide for authors.

--8<-- "snippets/abbr.md"
