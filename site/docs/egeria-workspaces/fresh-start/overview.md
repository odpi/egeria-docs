<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Freshstart Environment

The **freshstart** environment is a pre-configured environment that is designed for your work.  It is a good starting point for those who want to
start using Egeria for their own projects without having to configure everything from scratch.

It has Egeria's standard content packs, but no sample data.  People sign in with their own accounts, which you create.  If you want to learn Egeria with sample data, use [Quickstart](/egeria-workspaces/quick-start/overview) instead.  You can run both on one machine.

This page was checked for **Egeria Workspaces 6.4**.  The full guide is the [Freshstart README :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/egeria-freshstart/README.md){ target=gh }.

| What | Where |
|---|---|
| Egeria Portal | `https://localhost:7843` |
| Egeria platform | `https://localhost:8443` |
| JupyterLab | `http://localhost:7888` |

## Up and running with Freshstart

---8<-- "snippets/tasks/task-getting-workspaces.md"


??? tip "4. Set up your organization name"
    Edit the file `runtime-volumes/freshstart-platform-data/freshstart.application.properties` and set the `platform.organization.name` property to your organization name.  By default, it is empty.  Make your name match the name of the group that your users belong to, or the owners of metadata managed by this deployment of freshstart.  So, for example, use your team name if it is a team deployment, or the organization name if it is for the whole organization.

    For example, when [Robbie Records](/practices/coco-pharmaceuticals/personas/robbie-records) sets up his environment, he uses the name `Patient Records Data Sharing Hub`.

    ```yaml
    ###############################################
    ### Set up the name of who is running this platform.
    ##### If this is for personal use, add your own name.
    ##### If this is for your team, add your team name ...
    ################################################
    platform.organization.name=Patient Records Data Sharing Hub
    ```

??? tip "5. Set the portal's password for Egeria"
    The Egeria Portal has an Egeria account of its own, called `bootstrap`.  You need to give the portal this account's password before the first start.  There is no default, and the start-up command stops if it is missing.

    Create the file `compose-configs/egeria-freshstart/.env` with this line.  The [First run :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/compose-configs/egeria-freshstart/README.md#first-run){ target=gh } section of the README gives the account's initial password.

    ```ini
    EGERIA_ADMIN_CALLER_PASSWORD=<the bootstrap account's password>
    ```

    Keep this file private.  The start-up command adds other settings to it, and keeps your value.

??? tip "6. Run the start-up command"
    Now, from the `egeria-workspaces` directory,
    run the startup command.
    
    === "Single Machine Operation"
    
        if everything is to run on a single computer use the following command to start the environment:
    
        ```bash
        ./fresh-start-local
        ```
    
    === "Multi-Machine Operation"
        
        If you want to run Egeria as a server, that people can connect to from their own machines use the following command to start the environment:
    
        ```bash
        ./fresh-start-multi-host
        ```
    ____
 
    The script downloads and builds all the software needed by Egeria and starts it up.  The first run takes the longest.

    When the script ends, the Egeria platform is running, but its servers are still starting.  **Allow about 4 more minutes** before you sign in.

??? tip "7. Sign in to the Egeria Portal"

    The Egeria Portal is the web page that opens Egeria's [user interfaces](/user-interfaces).  Open it in your browser at:

    `https://localhost:7843`

    The first time, your browser warns you about the certificate, because the script made it for your machine.  Accept it once.

    1. Sign in as `bootstrap`, with its initial password.
    2. If you are asked for a new password, choose one.
    3. If you changed the password, put the new one in `compose-configs/egeria-freshstart/.env`, and run `./fresh-start-local` again.  Do this each time that you change it.

??? tip "8. Set up your users"

    Each person needs an Egeria account.  People can't register themselves.

    1. Sign in as `bootstrap`, and open **Admin**, and then **Egeria Users**.
    2. Select **Create User**, and fill in the person's details, roles and groups.
    3. Give the person their user id and first password.  They choose a new password when they first sign in.

    The same page can disable an account, enable it again, or reset its password.

    If **Admin** says that no platform was found, Egeria is still loading its content.  Wait about three minutes and try again.

    To learn how roles and groups control what people can see and do, see [Governance zoning](/features/governance-zoning/overview).

??? tip "9. Add your own content"

    Your catalog has no data of its own yet.  Good places to start are:

    * Connect Egeria to your databases, files and other systems, with its [integration connectors](/connectors).
    * Work through [Egeria's solutions](/egeria-solutions), and choose the one that matches what you need.
    * Write your glossary and other definitions in Markdown, with [Dr.Egeria](/user-interfaces/dr-egeria/overview).

## Stopping, starting again and updating

Run these commands from the `egeria-workspaces` directory.

| To | Do this |
|---|---|
| Stop Freshstart | `docker compose -p egeria-freshstart stop`, or stop the `egeria-freshstart` group in Docker Desktop.  Kafka and PostgreSQL keep running, because Quickstart shares them. |
| Start it again | `./fresh-start-local`.  It is safe to run at any time.  Your users and content are kept. |
| Update to the latest version | `git pull`, and then `./fresh-start-local`.  It rebuilds whatever has changed. |
| See the other options | `./fresh-start-local --help` |

Read the [release notes :material-github:](https://github.com/odpi/egeria-workspaces/blob/main/RELEASE_NOTES.md){ target=gh } before you move to a new release: some releases have a step to do first.

## Inside the Freshstart environment

![Freshstart Environment](egeria-workspaces-freshstart.svg)

--8<-- "snippets/abbr.md"
