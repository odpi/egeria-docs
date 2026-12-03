```mermaid
---
title: Components and Roles for Solution Blueprint - Db2 for Linux, UNIX and Windows Content Pack [7877a53c-3169-430f-99fa-8ec5bc8f51cc]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: div-rect, label: "*Solution Component*
**JDBC Database Cataloguer**"}
3@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
4@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Db2 for Linux, UNIX and Windows Relational Database Schema**"}
5@{ shape: subproc, label: "*Solution Component*
**Configure Db2 for Linux, UNIX and Windows Database Cataloguer**"}
6@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Db2 for Linux, UNIX and Windows Database Server**"}
7@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Db2 for Linux, UNIX and Windows Relational Database**"}
8@{ shape: subproc, label: "*Solution Component*
**Create Db2 for Linux, UNIX and Windows Database from Open Metadata**"}
9@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Db2 for Linux, UNIX and Windows Relational Database**"}
10@{ shape: subproc, label: "*Solution Component*
**Delete Db2 for Linux, UNIX and Windows Database from Open Metadata**"}
11@{ shape: subproc, label: "*Solution Component*
**Configure Db2 for Linux, UNIX and Windows Server Cataloguer**"}
12@{ shape: div-rect, label: "*Solution Component*
**Db2 for Linux, UNIX and Windows Server Cataloguer**"}
13@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Db2 for Linux, UNIX and Windows Relational Database Schema**"}
14@{ shape: subproc, label: "*Solution Component*
**Configure Db2 for Linux, UNIX and Windows Schema Cataloguer**"}
15@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Db2 for Linux, UNIX and Windows Relational Database**"}
16@{ shape: subproc, label: "*Solution Component*
**Create Db2 for Linux, UNIX and Windows Server asset in Open Metadata**"}
17@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Db2 for Linux, UNIX and Windows Database Server**"}
18@{ shape: subproc, label: "*Solution Component*
**Delete Db2 for Linux, UNIX and Windows Schema from Open Metadata**"}
19@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
20@{ shape: subproc, label: "*Solution Component*
**Survey Db2 for Linux, UNIX and Windows Database**"}
21@{ shape: rect, label: "*Solution Component*
**Db2 for Linux, UNIX and Windows Database Server**"}
22@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Db2 for Linux, UNIX and Windows Database Server**"}
23@{ shape: subproc, label: "*Solution Component*
**Create Db2 for Linux, UNIX and Windows Schema in Open Metadata**"}
24@{ shape: subproc, label: "*Solution Component*
**Delete Db2 for Linux, UNIX and Windows Server from Open Metadata**"}
25@{ shape: subproc, label: "*Solution Component*
**Survey a Db2 for Linux, UNIX and Windows Server**"}
5==>|"configures,
[Solution Linking Wire]"|2
14==>|"configures,
[Solution Linking Wire]"|2
2==>|"works with,
[Solution Linking Wire]"|21
12==>|"handoff,
[Solution Linking Wire]"|2
3==>|"delete Db2 for Linux, UNIX and Windows Relational Database Schema,
[Solution Component Actor]"|4
4==>|"step 1,
[Solution Linking Wire]"|18
15==>|"step 2,
[Solution Linking Wire]"|5
6==>|"step 1,
[Solution Linking Wire]"|24
3==>|"delete Db2 for Linux, UNIX and Windows Database Server,
[Solution Component Actor]"|6
7==>|"step 1,
[Solution Linking Wire]"|8
7==>|"step 2,
[Solution Linking Wire]"|20
7==>|"step 3,
[Solution Linking Wire]"|19
3==>|"requests survey,
[Solution Component Actor]"|7
15==>|"step 1,
[Solution Linking Wire]"|8
9==>|"step 1,
[Solution Linking Wire]"|10
3==>|"delete Db2 for Linux, UNIX and Windows Relational Database,
[Solution Component Actor]"|9
11==>|"configures,
[Solution Linking Wire]"|12
17==>|"step 2,
[Solution Linking Wire]"|11
12==>|"Catalog Resource,
[Solution Linking Wire]"|21
13==>|"step 2,
[Solution Linking Wire]"|14
13==>|"step 1,
[Solution Linking Wire]"|23
3==>|"requests catalog,
[Solution Component Actor]"|13
3==>|"requests catalog,
[Solution Component Actor]"|15
17==>|"step 1,
[Solution Linking Wire]"|16
22==>|"step 1,
[Solution Linking Wire]"|16
3==>|"requests catalog,
[Solution Component Actor]"|17
22==>|"step 3,
[Solution Linking Wire]"|19
20==>|"works with,
[Solution Linking Wire]"|21
25==>|"works with,
[Solution Linking Wire]"|21
3==>|"requests survey,
[Solution Component Actor]"|22
22==>|"step 2,
[Solution Linking Wire]"|25
end
style 22 color:#000000, fill:#DDA0DD, stroke:#000000
style 23 color:#000000, fill:#DDA0DD, stroke:#000000
style 24 color:#000000, fill:#DDA0DD, stroke:#000000
style 25 color:#000000, fill:#DDA0DD, stroke:#000000
style 10 color:#000000, fill:#DDA0DD, stroke:#000000
style 11 color:#000000, fill:#DDA0DD, stroke:#000000
style 12 color:#000000, fill:#DDA0DD, stroke:#000000
style 13 color:#000000, fill:#DDA0DD, stroke:#000000
style 14 color:#000000, fill:#DDA0DD, stroke:#000000
style 15 color:#000000, fill:#DDA0DD, stroke:#000000
style 16 color:#000000, fill:#DDA0DD, stroke:#000000
style 17 color:#000000, fill:#DDA0DD, stroke:#000000
style 18 color:#000000, fill:#DDA0DD, stroke:#000000
style 19 color:#000000, fill:#DDA0DD, stroke:#000000
style 1 color:#FFFFFF, fill:#3079ab, stroke:#000000
style 2 color:#000000, fill:#DDA0DD, stroke:#000000
style 3 color:#000000, fill:#FFE599, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#DDA0DD, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
style 9 color:#000000, fill:#DDA0DD, stroke:#000000
style 20 color:#000000, fill:#DDA0DD, stroke:#000000
style 21 color:#000000, fill:#DDA0DD, stroke:#000000
click 11 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 22 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 23 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 13 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 24 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 14 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 25 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 15 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 19 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/egeria-solutions/leveraging-db2luw/overview/" "Click for more documentation" _blank
click 20 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 21 "https://www.ibm.com/products/db2" "Click for more documentation" _blank
```
> Db2 for Linux, UNIX and Windows Content Pack: Solution blueprint supporting integration connectors connecting to IBM Db2 for Linux, UNIX and Windows Servers. (Extracted from 6.4-SNAPSHOT)
