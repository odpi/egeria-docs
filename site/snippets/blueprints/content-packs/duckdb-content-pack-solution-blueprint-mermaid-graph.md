```mermaid
---
title: Components and Roles for Solution Blueprint - DuckDB Content Pack [b3157da7-c2d4-45d4-838c-51c8967ac7c5]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: subproc, label: "*Solution Component*
**Configure DuckDB Schema Cataloguer**"}
3@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for DuckDB Relational Database**"}
4@{ shape: subproc, label: "*Solution Component*
**Create DuckDB Database from Open Metadata**"}
5@{ shape: subproc, label: "*Solution Component*
**Configure DuckDB Database Cataloguer**"}
6@{ shape: div-rect, label: "*Solution Component*
**DuckDB Database Cataloguer**"}
7@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for DuckDB Relational Database**"}
8@{ shape: subproc, label: "*Solution Component*
**Delete DuckDB Database from Open Metadata**"}
9@{ shape: lin-cyl, label: "*Solution Component*
**DuckDB Relational Database**"}
10@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
11@{ shape: subproc, label: "*Solution Component*
**Survey DuckDB Database**"}
12@{ shape: div-rect, label: "*Solution Component*
**JDBC Database Cataloguer**"}
13@{ shape: subproc, label: "*Solution Component*
**Create DuckDB Schema in Open Metadata**"}
14@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for DuckDB Relational Database Schema**"}
15@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
16@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for DuckDB Relational Database**"}
17@{ shape: subproc, label: "*Solution Component*
**Delete DuckDB Schema from Open Metadata**"}
18@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for DuckDB Relational Database Schema**"}
2==>|"configures,
[Solution Linking Wire]"|12
14==>|"step 2,
[Solution Linking Wire]"|2
3==>|"step 1,
[Solution Linking Wire]"|4
3==>|"step 3,
[Solution Linking Wire]"|10
3==>|"step 2,
[Solution Linking Wire]"|11
15==>|"requests survey,
[Solution Component Actor]"|3
7==>|"step 1,
[Solution Linking Wire]"|4
7==>|"step 2,
[Solution Linking Wire]"|5
5==>|"configures,
[Solution Linking Wire]"|6
6==>|"handoff,
[Solution Linking Wire]"|12
6==>|"Catalog Resource,
[Solution Linking Wire]"|9
15==>|"requests catalog,
[Solution Component Actor]"|7
16==>|"step 1,
[Solution Linking Wire]"|8
12==>|"works with,
[Solution Linking Wire]"|9
11==>|"works with,
[Solution Linking Wire]"|9
14==>|"step 1,
[Solution Linking Wire]"|13
15==>|"requests catalog,
[Solution Component Actor]"|14
15==>|"delete DuckDB Relational Database,
[Solution Component Actor]"|16
18==>|"step 1,
[Solution Linking Wire]"|17
15==>|"delete DuckDB Relational Database Schema,
[Solution Component Actor]"|18
end
style 11 color:#000000, fill:#DDA0DD, stroke:#000000
style 12 color:#000000, fill:#DDA0DD, stroke:#000000
style 13 color:#000000, fill:#DDA0DD, stroke:#000000
style 14 color:#000000, fill:#DDA0DD, stroke:#000000
style 15 color:#000000, fill:#FFE599, stroke:#000000
style 16 color:#000000, fill:#DDA0DD, stroke:#000000
style 17 color:#000000, fill:#DDA0DD, stroke:#000000
style 18 color:#000000, fill:#DDA0DD, stroke:#000000
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 2 color:#000000, fill:#DDA0DD, stroke:#000000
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
click 13 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 14 "https://egeria-project.org/egeria-solutions/leveraging-duckdb/overview/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/egeria-solutions/leveraging-duckdb/overview/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/egeria-solutions/leveraging-duckdb/overview/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/egeria-solutions/leveraging-duckdb/overview/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/egeria-solutions/leveraging-duckdb/overview/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 9 "https://duckdb.org/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
```
> DuckDB Content Pack: Solution blueprint supporting integration connectors connecting to DuckDB databases. (Extracted from 6.4-SNAPSHOT)
