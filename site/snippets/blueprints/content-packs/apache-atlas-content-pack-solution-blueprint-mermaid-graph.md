```mermaid
---
title: Components and Roles for Solution Blueprint - Apache Atlas Content Pack [819a7239-f1dc-43af-8501-c7a551655373]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Apache Atlas Server**"}
3@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
4@{ shape: subproc, label: "*Solution Component*
**Configure Apache Atlas Server Cataloguer**"}
5@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Apache Atlas Server**"}
6@{ shape: subproc, label: "*Solution Component*
**Survey an Apache Atlas Server**"}
7@{ shape: rect, label: "*Solution Component*
**Apache Atlas Server**"}
8@{ shape: subproc, label: "*Solution Component*
**Create Apache Atlas Server in Open Metadata**"}
9@{ shape: div-rect, label: "*Solution Component*
**Apache Atlas Exchange**"}
10@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Apache Atlas Server**"}
11@{ shape: subproc, label: "*Solution Component*
**Delete Apache Atlas Server from Open Metadata**"}
12@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
2==>|"step 2,
[Solution Linking Wire]"|6
2==>|"step 1,
[Solution Linking Wire]"|8
2==>|"step 3,
[Solution Linking Wire]"|12
3==>|"requests survey,
[Solution Component Actor]"|2
5==>|"step 2,
[Solution Linking Wire]"|4
4==>|"configures,
[Solution Linking Wire]"|9
5==>|"step 1,
[Solution Linking Wire]"|8
3==>|"requests catalog,
[Solution Component Actor]"|5
6==>|"works with,
[Solution Linking Wire]"|7
9==>|"Catalog Resource,
[Solution Linking Wire]"|7
10==>|"step 1,
[Solution Linking Wire]"|11
3==>|"delete Apache Atlas Server,
[Solution Component Actor]"|10
end
style 11 color:#000000, fill:#DDA0DD, stroke:#000000
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 12 color:#000000, fill:#DDA0DD, stroke:#000000
style 2 color:#000000, fill:#DDA0DD, stroke:#000000
style 3 color:#000000, fill:#FFE599, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#DDA0DD, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
style 9 color:#000000, fill:#DDA0DD, stroke:#000000
style 10 color:#000000, fill:#DDA0DD, stroke:#000000
click 11 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/egeria-solutions/leveraging-apache-atlas/overview/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/egeria-solutions/leveraging-apache-atlas/overview/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 7 "https://atlas.apache.org/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/egeria-solutions/leveraging-apache-atlas/overview/" "Click for more documentation" _blank
```
> Apache Atlas Content Pack: Solution blueprint supporting integration connectors connecting to Apache Atlas. (Extracted from 6.4-SNAPSHOT)
