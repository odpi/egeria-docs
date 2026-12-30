<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/resource-explorer-tech-preview.md"

# Example scenarios

These scenarios show [Resource Explorer](/user-interfaces/resource-explorer/overview) and Egeria working together on realistic jobs.  Resource Explorer takes the first look at a resource: what is in it, what it seems to be and what looks wrong.  Egeria then keeps checking it against what has been agreed, and records what needs action.

| Scenario | The question | How to follow it |
|---|---|---|
| [Learn Resource Explorer with Peter Profile](#learn-resource-explorer-with-peter-profile) | What are these three sources, and are they worth cataloging? | A tutorial, on the screen |
| [Find a new data source](#find-a-new-data-source) | Is there open data that I may use for this? | A walkthrough, on the screen |
| [A tablet-compaction sweep follows its campaign layout](#a-tablet-compaction-sweep-follows-its-campaign-layout) | Is this folder of results what it claims to be? | A workbook that you can run |

This page is a summary, checked for **Trellis 6.4** and **Egeria 6.4**.  The full steps are in the tutorial, the walkthrough and the workbook.  The people belong to the fictional [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) company.

We are looking for feedback on Resource Explorer: tell us what works for you and what does not by using the **Feedback** button on its screen, by raising an issue in the [egeria-trellis repository :material-github:](https://github.com/odpi/egeria-trellis/issues){ target=gh }, or by joining us on [Slack :fontawesome-brands-slack:](https://slack.lfaidata.foundation){ target=slack }.

## Learn Resource Explorer with Peter Profile

[Follow the tutorial :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/tutorial/README.md){ target=gh }

[Peter Profile](/practices/coco-pharmaceuticals/personas/peter-profile), an information analyst at Coco Pharmaceuticals, is given three sources to look at: a database, a folder of files and a public code repository.  He signs in, registers the three sources, and works down [the stages](/user-interfaces/resource-explorer/how-it-works#the-stages-a-funnel-from-cheap-to-costly), starting with a cheap first look at each one.  He learns to read the answers, including the ones that say nothing was found or nobody has looked yet.

The tutorial is being written one part at a time.  Registering the sources sends nothing to Egeria.  In part 5 Peter publishes the folder, so that Egeria's own folder survey can read it.

You need Resource Explorer running beside the [Quickstart](/egeria-workspaces/quick-start/overview): see [Running Resource Explorer](/user-interfaces/resource-explorer/running).

## Find a new data source

[Follow the walkthrough :material-github:](https://github.com/odpi/egeria-trellis/blob/main/packages/resource-explorer/docs/walkthrough-find-a-new-data-source.md){ target=gh }

A researcher needs data that their organization does not have, and wonders whether somebody has already published it.

1. In an investigation, say what you need: subjects, period, places, grain (such as daily, by county), license needs and formats.  Leave out what you do not know.
2. Search an open-data portal for it.  Resource Explorer says how many calls the search will make before it starts.
3. Choose the datasets that look useful, and import them into a work list.
4. Scout the shortlist, and set aside the ones that do not fit.
5. Look closer at the ones that are left.  Resource Explorer answers three questions: may we use it for our purpose, is it kept up to date, and what does it really cover?
6. Publish the one that you choose.  Its publisher and license are recorded in Egeria with it.

Where the publisher did not say something, the screen says "not reported by this source".  That is never shown as a zero.

You need a portal to search.  When none is registered yet, **Find open data** offers a list of suggested portals.

## A tablet-compaction sweep follows its campaign layout

[Run the workbook :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/coco-workbooks/8.%20manufacturing/compaction-sweep-follows-its-layout.ipynb){ target=gh }

### Who and why

A process engineer at Coco Pharmaceuticals' Bucharest site simulates tablet compaction as a design-of-experiments campaign.  The campaign is evidence for the quality-by-design (QbD) design space only if it is what it claims to be.  A copy of a design point, a scratch file or a misnamed folder must be caught before the results feed a decision.

[Peter Profile](/practices/coco-pharmaceuticals/personas/peter-profile), an information analyst, writes the layout that campaigns are expected to follow.

### The resources

Two small campaigns, one clean and one with deliberate faults, made from a public list of file names.  The files are empty, because only their names are checked.  A campaign looks like this:

```
campaign=2026-11-clean/
    _campaign_manifest.json
    _directory_schema.json
    baseline/                                         shared geometry, mesh and materials
    dp=001_pressure=125.0_cup=0.80_fric=0.10/         a design point that ran once
    dp=002_pressure=150.0_cup=0.80_fric=0.10/         a design point that was retried
        attempt=01/
        attempt=02/
```

### The path

1. Make the two campaigns.
2. Write an enforced [layout standard rule](/types/4/0438-Naming-Standards/#layoutstandardrule-entity) to Egeria with [Dr.Egeria](/user-interfaces/dr-egeria/overview), and link the two campaign folders to it.
3. Publish `cae-sweep`, the layout profile for this kind of campaign, as the rule's [layout specification](/types/5/0583-Folder-Layout-Semantics/#datafolderlayoutspecification-entity).
4. Run Egeria's folder survey on each folder, and read the conformance score and the path violations.
5. Run Resource Explorer's check on the same folders with the same profile, and compare.

### What you see

This is what Resource Explorer's check reports:

| Campaign | Conformance | Findings |
|---|---|---|
| clean | 100% | none |
| faulty | 91% | 5: a copied design point, a misnamed design point, a scratch file and two missing files |

The missing files are the interesting ones.  A design point needs its own `kpis.json` and `input_deck.inp` *unless* it keeps its runs in `attempt=NN/` folders.  The profile knows that, so it reports a file only where it is really missing.

The workbook shows Egeria's own score and violations for each folder.  Egeria counts its checks differently, so do not expect the two percentages to be equal.

!!! info "On an older platform"
    On an Egeria platform that does not have layout specifications, the workbook uses a simpler layout template.  The template cannot say "required unless", so Egeria does not report the two missing files: the clean campaign scores 100, and the faulty one scores 92 with three violations.

### What is written to Egeria

The layout; the layout standard rule; the two folders, each governed by the rule; and, for each survey, a [survey report](/concepts/survey-report) with the folder's conformance score and a [request for action](/types/6/0690-Request-For-Action) for each path violation.  Resource Explorer's checks in this scenario write nothing to Egeria.

### What you need

The [Quickstart](/egeria-workspaces/quick-start/overview) for Egeria 6.4.  You do not need Resource Explorer itself, because the workbook installs the check that it uses.  The workbook states the other requirements.

### What to read next

* [Checking a folder against a layout](/user-interfaces/resource-explorer/how-it-works#checking-a-folder-against-a-layout), for doing the same on Resource Explorer's screen.
* [Keeping directories to a standard layout](/egeria-solutions/leveraging-files/overview#keeping-directories-to-a-standard-layout), for how Egeria uses layouts.
* [Layout semantics workbooks :material-github:](https://github.com/odpi/egeria-workspaces/tree/main/coco-workbooks/7.%20layout-semantics){ target=gh }, for more examples of layouts.

!!! info "Further information"
    * [Resource Explorer](/user-interfaces/resource-explorer/overview) - what it is for, and who it is for.
    * [How Resource Explorer works](/user-interfaces/resource-explorer/how-it-works) - the ideas behind these scenarios.
    * [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) - the fictional company whose data the scenarios use.

--8<-- "snippets/abbr.md"
