<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Quickstart Environment

The **quickstart** environment is a pre-configured environment based around the [Coco Pharmaceuticals](/practices/coco-pharmaceuticals) scenarios, designed for
learning and experimentation.  It is a good starting point for those who are new to Egeria and want to
get a feel for the platform without having to configure everything from scratch.

This page was checked for **Egeria Workspaces 6.4**.  The full guide is the [Quickstart README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/egeria-quickstart/README.md){ target=gh }.

| What | Where |
|---|---|
| Egeria Portal | `https://localhost:8843` |
| Egeria platform | `https://localhost:9443` |
| JupyterLab | `http://localhost:8888` |

<div class="video-wrapper">
    <iframe width="560" height="315" src="https://www.youtube.com/embed/1Sfu5mHA1u8" title="YouTube video player" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
</div>

The instructions below will guide you through the process of setting up the environment on your own computer.  There is also a public version of the environment that you can use to explore Egeria, called the [Egeria Quickstart Demo Sandbox](/egeria-workspaces/demo-environment/overview).

## Up and running with Quickstart

---8<-- "snippets/tasks/task-getting-workspaces.md"

??? tip "4. Run the start-up command"

    Now, from the `egeria-workspaces` directory,
    run the start up command.
    
    === "Single Machine Operation"
    
        if everything is to run on a single computer use the following command to start the environment:
    
        ```bash
        ./quick-start-local
        ```
    
    === "Multi-Machine Operation"
    
        If you want to run Egeria as a server, that people can connect to from their own machines use the following command to start the environment:
    
        ```bash
        ./quick-start-multi-host
        ```
    ____
    
    
    The script downloads and builds all the software needed by Egeria and starts it up.  The first run took about 25 minutes on a new Mac, and most of that was downloads.  Later runs are much faster.  Docker needs at least 8GB of memory.

    When the script ends, the Egeria platform is running, but its servers are still starting.  **Allow about 4 more minutes.**

??? tip "5. Open the Egeria Portal"

    The Egeria Portal is the web page that opens Egeria's [user interfaces](/user-interfaces).  Open it in your browser at:

    `https://localhost:8843`

    The first time, your browser warns you about the certificate, because the script made it for your machine.  Accept it once.

    On Docker Desktop the portal answers on `localhost` only.  To reach it from other machines on a network that you trust, start with `./quick-start-local --lan`.

??? tip "6. Select a persona"

    Selecting a persona logs you into the quickstart environment with the credentials for that persona.  This affects the view of the metadata, and the access privileges you have when exploring the system.  No-one can see everything.  So pick a persona closest to your interest.  For example, if you are interested in metadata about systems, pick **Gary Geeke**, if you like to explore their data governance program, pick **Jules Keeper** and so on. 

    The persona supported by the Quickstart environment are:

    * [Erin Overview](/practices/coco-pharmaceuticals/personas/erin-overview) - Erin is an information architect involved in the data governance program and the data aspects of their [business transformation](/practices/coco-pharmaceuticals).
    * [Gary Geeke](/practices/coco-pharmaceuticals/personas/gary-geeke) - Gary is their infrastructure lead.  He is building the inventory of their systems and a governance program on top.
    * [Jules Keeper](/practices/coco-pharmaceuticals/personas/jules-keeper) - Jules is the CDO, responsible for the data governance program.
    * [Peter Profile](/practices/coco-pharmaceuticals/personas/peter-profile) - Peter is a Data Engineer working on digital products and the supply chains used for clinical trials.
    * [Callie Quartile](/practices/coco-pharmaceuticals/personas/callie-quartile) - Callie is a data scientist working on clinical trials.
    * [Ivor Padlock](/practices/coco-pharmaceuticals/personas/ivor-padlock) - Ivor is the head of security and is setting up their security governance.
    * [Faith Broker](/practices/coco-pharmaceuticals/personas/faith-broker) - Faith is the head of HR and CPO and so is interested in the protection of personal data.
    * [Polly Tasker](/practices/coco-pharmaceuticals/personas/polly-tasker) - Polly is a senior IT Project Manager and is responsible for the IT governance program.
    * [Tom Tally](/practices/coco-pharmaceuticals/personas/tom-tally) - Tom leads the sustainability program.
    * [Lemmie Stage](/practices/coco-pharmaceuticals/personas/lemmie-stage) - Lemmie is a DevOps specialist looking to automate the capture of the IT landscape.
    * [Stew Faster](/practices/coco-pharmaceuticals/personas/stew-faster) - Stew is head of manufacturing. He is leading the digitization of the manufacturing plants.
 

??? tip "7. Start exploring the open metadata ecosystem"

    Here is a first thing to try:

    1. In the portal, choose the persona **Erin Overview**.
    2. Open the **Resource Locator** tile, and search for `clinical`.
    3. Select a result to see what it is, what it contains and who owns it.
    4. Open **The Catalog** and **Lineage Explorer** to look at the same organization in other ways.

    If there is little to see, wait a few minutes: Coco Pharmaceuticals' data is still loading.

    After that, there are no set paths to follow.  Each of the [Coco Pharmaceuticals scenarios](/practices/coco-pharmaceuticals) includes suggestions on how to explore Egeria in the context of that scenario.   

## Stopping, starting again and updating

Run these commands from the `egeria-workspaces` directory.

| To | Do this |
|---|---|
| Stop Quickstart | `docker compose -p egeria-quickstart stop`, or stop the `egeria-quickstart` group in Docker Desktop.  Kafka and PostgreSQL keep running, because Freshstart shares them. |
| Start it again | `./quick-start-local`.  It is safe to run at any time.  What you added to Egeria is kept. |
| Update to the latest version | `git pull`, and then `./quick-start-local`.  It rebuilds whatever has changed. |
| See the other options | `./quick-start-local --help` |

Read the [release notes :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/RELEASE_NOTES.md){ target=gh } before you move to a new release: some releases have a step to do first.

## Adding Resource Explorer and Egeria Advisor

[Resource Explorer](/user-interfaces/resource-explorer/overview) finds and judges data, files and code that are not in the catalog yet.  Egeria Advisor answers questions in plain language.  Both are part of [Trellis](/concepts/trellis), which is a technical preview.

They run in containers beside Quickstart, and open from tiles in the Egeria Portal.  Start Quickstart first, and then follow the [Trellis runtime guide :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/optional-associated-runtimes/trellis/README.md){ target=gh }.

## Inside the Quickstart environment


![Quickstart Environment](egeria-workspaces-quickstart.svg)


--8<-- "snippets/abbr.md"
