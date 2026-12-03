```mermaid
---
title: Components and Roles for Solution Blueprint - PostgreSQL Content Pack [9c0e55dc-96b4-42de-8cd8-e4b2e2b92a38]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: subproc, label: "*Solution Component*
**Configure PostgreSQL Schema Cataloguer**"}
3@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for PostgreSQL Relational Database**"}
4@{ shape: div-rect, label: "*Solution Component*
**JDBC Database Cataloguer**"}
5@{ shape: subproc, label: "*Solution Component*
**Delete PostgreSQL Database from Open Metadata**"}
6@{ shape: subproc, label: "*Solution Component*
**Create PostgreSQL Schema in Open Metadata**"}
7@{ shape: subproc, label: "*Solution Component*
**Create PostgreSQL Server asset in Open Metadata**"}
8@{ shape: subproc, label: "*Solution Component*
**Survey PostgreSQL Database**"}
9@{ shape: subproc, label: "*Solution Component*
**Delete PostgreSQL Schema from Open Metadata**"}
10@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for PostgreSQL Server**"}
11@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for PostgreSQL Relational Database Schema**"}
12@{ shape: subproc, label: "*Solution Component*
**Configure PostgreSQL Database Cataloguer**"}
13@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for PostgreSQL Server**"}
14@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
15@{ shape: subproc, label: "*Solution Component*
**Survey a PostgreSQL Server**"}
16@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
17@{ shape: div-rect, label: "*Solution Component*
**PostgreSQL Server Cataloguer**"}
18@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for PostgreSQL Relational Database**"}
19@{ shape: subproc, label: "*Solution Component*
**Configure PostgreSQL Server Cataloguer**"}
20@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for PostgreSQL Relational Database**"}
21@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for PostgreSQL Relational Database Schema**"}
22@{ shape: subproc, label: "*Solution Component*
**Create PostgreSQL Database from Open Metadata**"}
23@{ shape: subproc, label: "*Solution Component*
**Delete PostgreSQL Server from Open Metadata**"}
24@{ shape: rect, label: "*Solution Component*
**PostgreSQL Server**"}
25@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for PostgreSQL Server**"}
21==>|"step 2,
[Solution Linking Wire]"|2
2==>|"configures,
[Solution Linking Wire]"|4
3==>|"step 1,
[Solution Linking Wire]"|22
3==>|"step 3,
[Solution Linking Wire]"|16
3==>|"step 2,
[Solution Linking Wire]"|8
14==>|"requests survey,
[Solution Component Actor]"|3
17==>|"handoff,
[Solution Linking Wire]"|4
12==>|"configures,
[Solution Linking Wire]"|4
4==>|"works with,
[Solution Linking Wire]"|24
20==>|"step 1,
[Solution Linking Wire]"|5
21==>|"step 1,
[Solution Linking Wire]"|6
25==>|"step 1,
[Solution Linking Wire]"|7
10==>|"step 1,
[Solution Linking Wire]"|7
8==>|"works with,
[Solution Linking Wire]"|24
11==>|"step 1,
[Solution Linking Wire]"|9
14==>|"requests survey,
[Solution Component Actor]"|10
10==>|"step 2,
[Solution Linking Wire]"|15
10==>|"step 3,
[Solution Linking Wire]"|16
14==>|"delete PostgreSQL Relational Database Schema,
[Solution Component Actor]"|11
18==>|"step 2,
[Solution Linking Wire]"|12
14==>|"delete PostgreSQL Server,
[Solution Component Actor]"|13
13==>|"step 1,
[Solution Linking Wire]"|23
15==>|"works with,
[Solution Linking Wire]"|24
19==>|"configures,
[Solution Linking Wire]"|17
17==>|"Catalog Resource,
[Solution Linking Wire]"|24
14==>|"requests catalog,
[Solution Component Actor]"|18
18==>|"step 1,
[Solution Linking Wire]"|22
25==>|"step 2,
[Solution Linking Wire]"|19
14==>|"delete PostgreSQL Relational Database,
[Solution Component Actor]"|20
14==>|"requests catalog,
[Solution Component Actor]"|21
14==>|"requests catalog,
[Solution Component Actor]"|25
end
style 22 color:#000000, fill:#DDA0DD, stroke:#000000
style 23 color:#000000, fill:#DDA0DD, stroke:#000000
style 24 color:#000000, fill:#DDA0DD, stroke:#000000
style 25 color:#000000, fill:#DDA0DD, stroke:#000000
style 10 color:#000000, fill:#DDA0DD, stroke:#000000
style 11 color:#000000, fill:#DDA0DD, stroke:#000000
style 12 color:#000000, fill:#DDA0DD, stroke:#000000
style 13 color:#000000, fill:#DDA0DD, stroke:#000000
style 14 color:#000000, fill:#FFE599, stroke:#000000
style 15 color:#000000, fill:#DDA0DD, stroke:#000000
style 16 color:#000000, fill:#DDA0DD, stroke:#000000
style 17 color:#000000, fill:#DDA0DD, stroke:#000000
style 18 color:#000000, fill:#DDA0DD, stroke:#000000
style 19 color:#000000, fill:#DDA0DD, stroke:#000000
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 2 color:#000000, fill:#DDA0DD, stroke:#000000
style 3 color:#000000, fill:#DDA0DD, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#DDA0DD, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
style 9 color:#000000, fill:#DDA0DD, stroke:#000000
style 20 color:#000000, fill:#DDA0DD, stroke:#000000
style 21 color:#000000, fill:#DDA0DD, stroke:#000000
click 11 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 22 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 23 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 13 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 24 "https://www.postgresql.org/" "Click for more documentation" _blank
click 25 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 15 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 19 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 20 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
click 21 "https://egeria-project.org/egeria-solutions/leveraging-postgres/overview/" "Click for more documentation" _blank
```
> PostgreSQL Content Pack: Solution blueprint supporting integration connectors connecting to PostgreSQL Servers. (Extracted from 6.4-SNAPSHOT)
