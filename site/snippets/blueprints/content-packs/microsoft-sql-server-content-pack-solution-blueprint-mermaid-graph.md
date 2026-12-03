```mermaid
---
title: Components and Roles for Solution Blueprint - Microsoft SQL Server Content Pack [1e1ef7f9-3847-4da2-9df0-ab01b1448d2d]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: div-rect, label: "*Solution Component*
**JDBC Database Cataloguer**"}
3@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
4@{ shape: subproc, label: "*Solution Component*
**Configure Microsoft SQL Server Database Cataloguer**"}
5@{ shape: subproc, label: "*Solution Component*
**Create Microsoft SQL Server Database from Open Metadata**"}
6@{ shape: subproc, label: "*Solution Component*
**Configure Microsoft SQL Server Cataloguer**"}
7@{ shape: div-rect, label: "*Solution Component*
**Microsoft SQL Server Cataloguer**"}
8@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Microsoft SQL Server Relational Database Schema**"}
9@{ shape: subproc, label: "*Solution Component*
**Delete Microsoft SQL Server Database from Open Metadata**"}
10@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Microsoft SQL Server Relational Database**"}
11@{ shape: subproc, label: "*Solution Component*
**Delete Microsoft SQL Server from Open Metadata**"}
12@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Microsoft SQL Server Relational Database Schema**"}
13@{ shape: subproc, label: "*Solution Component*
**Delete Microsoft SQL Server Schema from Open Metadata**"}
14@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Microsoft SQL Server Relational Database**"}
15@{ shape: rect, label: "*Solution Component*
**Microsoft SQL Server**"}
16@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
17@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Microsoft SQL Server**"}
18@{ shape: subproc, label: "*Solution Component*
**Survey Microsoft SQL Server Database**"}
19@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Microsoft SQL Server**"}
20@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Microsoft SQL Server**"}
21@{ shape: subproc, label: "*Solution Component*
**Survey a Microsoft SQL Server**"}
22@{ shape: subproc, label: "*Solution Component*
**Create Microsoft SQL Server Schema in Open Metadata**"}
23@{ shape: subproc, label: "*Solution Component*
**Configure Microsoft SQL Server Schema Cataloguer**"}
24@{ shape: subproc, label: "*Solution Component*
**Create Microsoft SQL Server asset in Open Metadata**"}
25@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Microsoft SQL Server Relational Database**"}
2==>|"works with,
[Solution Linking Wire]"|15
23==>|"configures,
[Solution Linking Wire]"|2
4==>|"configures,
[Solution Linking Wire]"|2
7==>|"handoff,
[Solution Linking Wire]"|2
19==>|"step 3,
[Solution Linking Wire]"|3
14==>|"step 3,
[Solution Linking Wire]"|3
25==>|"step 2,
[Solution Linking Wire]"|4
14==>|"step 1,
[Solution Linking Wire]"|5
25==>|"step 1,
[Solution Linking Wire]"|5
17==>|"step 2,
[Solution Linking Wire]"|6
6==>|"configures,
[Solution Linking Wire]"|7
7==>|"Catalog Resource,
[Solution Linking Wire]"|15
16==>|"delete Microsoft SQL Server Relational Database Schema,
[Solution Component Actor]"|8
8==>|"step 1,
[Solution Linking Wire]"|13
10==>|"step 1,
[Solution Linking Wire]"|9
16==>|"delete Microsoft SQL Server Relational Database,
[Solution Component Actor]"|10
20==>|"step 1,
[Solution Linking Wire]"|11
12==>|"step 2,
[Solution Linking Wire]"|23
12==>|"step 1,
[Solution Linking Wire]"|22
16==>|"requests catalog,
[Solution Component Actor]"|12
14==>|"step 2,
[Solution Linking Wire]"|18
16==>|"requests survey,
[Solution Component Actor]"|14
21==>|"works with,
[Solution Linking Wire]"|15
18==>|"works with,
[Solution Linking Wire]"|15
17==>|"step 1,
[Solution Linking Wire]"|24
16==>|"requests catalog,
[Solution Component Actor]"|17
19==>|"step 2,
[Solution Linking Wire]"|21
19==>|"step 1,
[Solution Linking Wire]"|24
16==>|"requests survey,
[Solution Component Actor]"|19
16==>|"delete Microsoft SQL Server,
[Solution Component Actor]"|20
16==>|"requests catalog,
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
style 14 color:#000000, fill:#DDA0DD, stroke:#000000
style 15 color:#000000, fill:#DDA0DD, stroke:#000000
style 16 color:#000000, fill:#FFE599, stroke:#000000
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
click 11 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 22 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 23 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 13 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 24 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 14 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 25 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 15 "https://www.microsoft.com/en-us/sql-server/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 19 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 9 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 20 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/egeria-solutions/leveraging-mssql/overview/" "Click for more documentation" _blank
click 21 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
```
> Microsoft SQL Server Content Pack: Solution blueprint supporting integration connectors connecting to Microsoft SQL Servers. (Extracted from 6.4-SNAPSHOT)
