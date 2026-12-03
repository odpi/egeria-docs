```mermaid
---
title: Components and Roles for Solution Blueprint - Egeria Content Pack [4d033711-0449-4d67-bf98-c7bfcae86b8c]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: subproc, label: "*Solution Component*
**Configure the OMAG Server Platform Cataloguer**"}
3@{ shape: rect, label: "*Solution Component*
**OMAG Server Platform**"}
4@{ shape: subproc, label: "*Solution Component*
**Delete OMAG Server Platform from Open Metadata**"}
5@{ shape: rect, label: "*Solution Component*
**Metadata Access Store**"}
6@{ shape: div-rect, label: "*Solution Component*
**OMAG Server Platform Cataloguer**"}
7@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
8@{ shape: subproc, label: "*Solution Component*
**Create OMAG Server Platform in Open Metadata**"}
2==>|"configures,
[Solution Linking Wire]"|6
7==>|"requests,
[Solution Component Actor]"|2
6==>|"Catalog Resource,
[Solution Linking Wire]"|3
4==>|"metadata,
[Solution Linking Wire]"|5
7==>|"requests,
[Solution Component Actor]"|4
8==>|"metadata,
[Solution Linking Wire]"|5
6==>|"metadata,
[Solution Linking Wire]"|5
7==>|"requests,
[Solution Component Actor]"|8
end
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 2 color:#000000, fill:#DDA0DD, stroke:#000000
style 3 color:#000000, fill:#DDA0DD, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#FFE599, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
click 2 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/concepts/omag-server-platform/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/metadata-access-store/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
```
> Egeria Content Pack: Solution blueprint containing integration connectors for working with Egeria's infrastructure. (Extracted from 6.4-SNAPSHOT)
