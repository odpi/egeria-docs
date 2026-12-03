```mermaid
---
title: Components and Roles for Solution Blueprint - Bitol Content Pack [3e0f7f64-4563-471d-92d3-63e1cd9bc591]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
3@{ shape: div-rect, label: "*Solution Component*
**Bitol Document Publisher**"}
4@{ shape: subproc, label: "*Solution Component*
**Wait For Steward**"}
5@{ shape: subproc, label: "*Solution Component*
**Get Element Type**"}
6@{ shape: subproc, label: "*Solution Component*
**Evaluate Data Contract**"}
7@{ shape: subproc, label: "*Solution Component*
**Inform Steward**"}
8@{ shape: processes, label: "*Solution Component*
**Enforce Data Contract**"}
9@{ shape: div-rect, label: "*Solution Component*
**Bitol Data Contract Cataloguer**"}
10@{ shape: lin-cyl, label: "*Solution Component*
**File System Directory**"}
11@{ shape: subproc, label: "*Solution Component*
**Record Decision**"}
12@{ shape: div-rect, label: "*Solution Component*
**Bitol Files Receiver**"}
13@{ shape: lin-cyl, label: "*Solution Component*
**Apache Kafka Topic**"}
14@{ shape: div-rect, label: "*Solution Component*
**Bitol Event Receiver**"}
15@{ shape: div-rect, label: "*Solution Component*
**Bitol Data Product Cataloguer**"}
16@{ shape: subproc, label: "*Solution Component*
**Set Zone Membership**"}
17@{ shape: rect, label: "*Solution Component*
**Metadata Access Store**"}
18@{ shape: div-rect, label: "*Solution Component*
**Bitol File Store**"}
3==>|"distribute documents,
[Solution Linking Wire]"|18
3==>|"metadata,
[Solution Linking Wire]"|17
8==>|"step 5,
[Solution Linking Wire]"|4
4==>|"metadata,
[Solution Linking Wire]"|17
8==>|"step 1,
[Solution Linking Wire]"|5
5==>|"metadata,
[Solution Linking Wire]"|17
6==>|"metadata,
[Solution Linking Wire]"|17
8==>|"steps 2 and 6,
[Solution Linking Wire]"|6
7==>|"metadata,
[Solution Linking Wire]"|17
8==>|"step 4,
[Solution Linking Wire]"|7
8==>|"step 8,
[Solution Linking Wire]"|11
8==>|"steps 3 and 7,
[Solution Linking Wire]"|16
2==>|"requests contract enforcement,
[Solution Component Actor]"|8
9==>|"metadata,
[Solution Linking Wire]"|17
14==>|"distribute documents,
[Solution Linking Wire]"|9
12==>|"distribute documents,
[Solution Linking Wire]"|9
12==>|"Catalog Resource,
[Solution Linking Wire]"|10
18==>|"Catalog Resource,
[Solution Linking Wire]"|10
11==>|"metadata,
[Solution Linking Wire]"|17
12==>|"distribute documents,
[Solution Linking Wire]"|15
14==>|"distribute documents,
[Solution Linking Wire]"|18
14==>|"distribute documents,
[Solution Linking Wire]"|15
15==>|"metadata,
[Solution Linking Wire]"|17
16==>|"metadata,
[Solution Linking Wire]"|17
end
style 11 color:#000000, fill:#DDA0DD, stroke:#000000
style 12 color:#000000, fill:#DDA0DD, stroke:#000000
style 13 color:#000000, fill:#DDA0DD, stroke:#000000
style 14 color:#000000, fill:#DDA0DD, stroke:#000000
style 15 color:#000000, fill:#DDA0DD, stroke:#000000
style 16 color:#000000, fill:#DDA0DD, stroke:#000000
style 17 color:#000000, fill:#DDA0DD, stroke:#000000
style 18 color:#000000, fill:#DDA0DD, stroke:#000000
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 2 color:#000000, fill:#FFE599, stroke:#000000
style 3 color:#000000, fill:#DDA0DD, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#DDA0DD, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
style 9 color:#000000, fill:#DDA0DD, stroke:#000000
style 10 color:#000000, fill:#DDA0DD, stroke:#000000
click 11 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 13 "https://kafka.apache.org/" "Click for more documentation" _blank
click 14 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 15 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/concepts/metadata-access-store/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/content-packs/bitol-content-pack/overview/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/types/2/0220-Files-and-Folders/" "Click for more documentation" _blank
```
> Bitol Content Pack: Solution blueprint containing integration connectors for working with Bitol data contract (ODCS) and data product (ODPS) documents. (Extracted from 6.4-SNAPSHOT)
