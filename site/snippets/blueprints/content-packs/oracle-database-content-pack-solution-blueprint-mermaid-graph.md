```mermaid
---
title: Components and Roles for Solution Blueprint - Oracle Database Content Pack [f1061cf4-cd30-4a03-81f9-bfdb54d6f764]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
3@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Oracle Database Server**"}
4@{ shape: subproc, label: "*Solution Component*
**Create Oracle Database Server asset in Open Metadata**"}
5@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Oracle Relational Database Schema**"}
6@{ shape: subproc, label: "*Solution Component*
**Delete Oracle Database Server from Open Metadata**"}
7@{ shape: subproc, label: "*Solution Component*
**Create Oracle Schema in Open Metadata**"}
8@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Oracle Relational Database Schema**"}
9@{ shape: subproc, label: "*Solution Component*
**Survey an Oracle Database Server**"}
10@{ shape: subproc, label: "*Solution Component*
**Delete Oracle Schema from Open Metadata**"}
11@{ shape: div-rect, label: "*Solution Component*
**Oracle Database Server Cataloguer**"}
12@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Oracle Database Server**"}
13@{ shape: div-rect, label: "*Solution Component*
**JDBC Database Cataloguer**"}
14@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
15@{ shape: subproc, label: "*Solution Component*
**Delete Oracle Pluggable Database from Open Metadata**"}
16@{ shape: subproc, label: "*Solution Component*
**Create Oracle Pluggable Database from Open Metadata**"}
17@{ shape: subproc, label: "*Solution Component*
**Configure Oracle Schema Cataloguer**"}
18@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Oracle Relational Database**"}
19@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Oracle Relational Database**"}
20@{ shape: rect, label: "*Solution Component*
**Oracle Database Server**"}
21@{ shape: subproc, label: "*Solution Component*
**Configure Oracle Database Server Cataloguer**"}
22@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Oracle Database Server**"}
23@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Oracle Relational Database**"}
24@{ shape: subproc, label: "*Solution Component*
**Survey Oracle Pluggable Database**"}
25@{ shape: subproc, label: "*Solution Component*
**Configure Oracle Pluggable Database Cataloguer**"}
22==>|"step 3,
[Solution Linking Wire]"|2
18==>|"step 3,
[Solution Linking Wire]"|2
14==>|"delete Oracle Database Server,
[Solution Component Actor]"|3
3==>|"step 1,
[Solution Linking Wire]"|6
22==>|"step 1,
[Solution Linking Wire]"|4
12==>|"step 1,
[Solution Linking Wire]"|4
5==>|"step 1,
[Solution Linking Wire]"|7
5==>|"step 2,
[Solution Linking Wire]"|17
14==>|"requests catalog,
[Solution Component Actor]"|5
14==>|"delete Oracle Relational Database Schema,
[Solution Component Actor]"|8
8==>|"step 1,
[Solution Linking Wire]"|10
22==>|"step 2,
[Solution Linking Wire]"|9
9==>|"works with,
[Solution Linking Wire]"|20
11==>|"handoff,
[Solution Linking Wire]"|13
11==>|"Catalog Resource,
[Solution Linking Wire]"|20
21==>|"configures,
[Solution Linking Wire]"|11
12==>|"step 2,
[Solution Linking Wire]"|21
14==>|"requests catalog,
[Solution Component Actor]"|12
17==>|"configures,
[Solution Linking Wire]"|13
25==>|"configures,
[Solution Linking Wire]"|13
13==>|"works with,
[Solution Linking Wire]"|20
19==>|"step 1,
[Solution Linking Wire]"|15
23==>|"step 1,
[Solution Linking Wire]"|16
18==>|"step 1,
[Solution Linking Wire]"|16
14==>|"requests survey,
[Solution Component Actor]"|18
18==>|"step 2,
[Solution Linking Wire]"|24
14==>|"delete Oracle Relational Database,
[Solution Component Actor]"|19
24==>|"works with,
[Solution Linking Wire]"|20
14==>|"requests survey,
[Solution Component Actor]"|22
23==>|"step 2,
[Solution Linking Wire]"|25
14==>|"requests catalog,
[Solution Component Actor]"|23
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
click 11 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 22 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 23 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 13 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 24 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 25 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 15 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 19 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/egeria-solutions/leveraging-oracle/overview/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 20 "https://www.oracle.com/database/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 21 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
```
> Oracle Database Content Pack: Solution blueprint supporting integration connectors connecting to Oracle Database Servers. (Extracted from 6.4-SNAPSHOT)
