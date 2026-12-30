---
hide:
- toc
---

<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Egeria Explorer

**Egeria Explorer** is a user interface for exploring open metadata.  It provides a navigable view of the open metadata knowledge graph, and allows users to browse and search for the detail they need.

This is the home page for Egeria Explorer.  Each tile is an entry point into Egeria's knowledge graph.

![Egeria Explorer](egeria-explorer.png)
> This is the home page showing the different entry points into Egeria's knowldege graph.

Once you select a tile, the list of matching elements is displayed.  You can filter the list or select an element to see its detail.

![View of a solution blueprint](solution-blueprint-display.png)
> This is the detail page for a specific element.

On the detail page it is possible to see the properties of the element, its mermaid graphs, and the lists of relationships to other elements.  There are buttons and links to navigate to related elements.

Egeria Explorer also provides access to reference information. For example, the **Type Explorer** tile takes you to a navigable view of the open metadata type system that acts as the schema of the open metadata knowledge graph. 

![View of a type definition](context-event-type.png)
> This is the detail page for a type definition.

The **Valid Values** tile lists the valid value sets for open metadata properties.  

![View of a valid value list](deployedImplementationType-valid-values.png)
> This is the detail page for a valid value.  It is for *deployedImplementationType which identifies the different types of technology recognised by Egeria.

## Looking up decisions

The **Decisions** tile lists the [decisions](/types/0/0018-Decisions) that are recorded in open metadata.  Use it when you need to know why something was decided, what was looked at first, and whether the decision still stands.  It is new in Egeria Workspaces 6.4, and is in both the [Quickstart](/egeria-workspaces/quick-start/overview) and [Freshstart](/egeria-workspaces/fresh-start/overview) portals.

1. On the home page, choose the **Decisions** tile in the **Review** group.
2. Select a decision from the list.  The filter box narrows the list.
3. Read the top of the page: the decision's disposition (such as *Operate while the identified risks are treated*), its importance and its status, and then its summary, scope, implications and notes.
4. Look at **Dates**.  A review date that has passed is shown as **Review overdue**, and a decision that has run out as **Expired**.
5. Follow **Assessed inputs** to what was assessed, by whom and when, and **Outcomes** to what came of the decision.  Something that was assessed more than once has a row for each assessment.

If there are none yet, the list says so.  A decision with no review date says *No review date*, so it is never mistaken for one that is up to date.

To try it, load Coco Pharmaceuticals' [threat models :material-github:](https://github.com/odpi/egeria-workspaces/tree/main/coco-workbooks/4.%20keeping-safe/threat-models){ target=gh }.  They record four decisions, one for each system that Simon Burr assessed, with the risks and controls as outcomes.  They are not loaded when Quickstart starts.  An administrator can run them from [Data Initialization :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/portal-docs/tools/data-initialization.md){ target=gh }, where the batch is called *Coco - 4. Threat Models*.  The workbooks' README lists what to load first.  See [Threat modelling](/egeria-solutions/threat-modelling/overview) for the method.

To record your own, use the [Create Decision :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/templates/basic/Governance%20Officer/Create_Decision.md){ target=gh } command in [Dr.Egeria](/user-interfaces/dr-egeria/overview).

## Reading a large blueprint with solution boundaries

A [solution boundary](/types/7/0740-Solution-Blueprints/#solutionboundary-entity) groups some of the components and roles of a [solution blueprint](/concepts/solution-blueprint).  Use boundaries to read a large blueprint one part at a time.  They are new in Egeria 6.4, and are in both the Quickstart and Freshstart portals.

1. On the home page, choose the **Solution Architect** tile, and then the **Boundaries** tab.
2. Select a boundary under **Solution Boundaries**.  **Design Model Boundaries**, which organize other kinds of design model, are listed below them.
3. Under **Members**, open the tree to see the components, roles and smaller boundaries inside it.  **View** opens any of them.
4. Look at the diagram further down the page, which shows only this part of the solution.

You can also start from a blueprint or a component: **Member of boundary** on its page lists the boundaries that it belongs to.

If there are none yet, the list says *No solution boundaries found*.  A boundary with nothing in it says *This boundary has no members*.  This page only shows boundaries.  To make one, use [Create Solution Boundary :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/portal-docs/tools/dr-egeria/templates-advanced.md#create-a-solution-boundary){ target=gh } in Dr.Egeria, and then add its members.

Coco Pharmaceuticals' sample data has no solution boundaries yet.

!!! attention "Work In Progress"
    The sections on decisions and solution boundaries describe new function in version 6.4 of Egeria.  See the [release notes](/release-notes/next) for its progress.


--8<-- "snippets/abbr.md"