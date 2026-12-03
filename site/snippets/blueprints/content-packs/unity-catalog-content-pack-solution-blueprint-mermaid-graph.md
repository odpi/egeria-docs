```mermaid
---
title: Components and Roles for Solution Blueprint - Unity Catalog Content Pack [548661f1-e792-4acd-8dc2-0aa41187d6d2]
---
flowchart TD
%%{init: {"flowchart": {"htmlLabels": false}} }%%

subgraph 1 [Components and Actors]
2@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Databricks Unity Catalog Server**"}
3@{ shape: div-rect, label: "*Solution Component*
**Unity Catalog Server Exchange**"}
4@{ shape: subproc, label: "*Solution Component*
**Survey Unity Catalog Catalog**"}
5@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Databricks Unity Catalog Server**"}
6@{ shape: processes, label: "*Solution Component*
**Provision Governance Action Process for UnityCatalogCatalog**"}
7@{ shape: subproc, label: "*Solution Component*
**Create an OSS Unity Catalog Server in Open Metadata**"}
8@{ shape: div-rect, label: "*Solution Component*
**Unity Catalog Asset Exchange**"}
9@{ shape: trap-t, label: "*Solution Actor Role*
**Open Metadata User**"}
10@{ shape: subproc, label: "*Solution Component*
**Configure the Unity Catalog Server Cataloguer**"}
11@{ shape: subproc, label: "*Solution Component*
**Create a Databricks Unity Catalog Server in Open Metadata**"}
12@{ shape: subproc, label: "*Solution Component*
**Provision Unity Catalog Resource**"}
13@{ shape: processes, label: "*Solution Component*
**Provision Governance Action Process for UnityCatalogVolume**"}
14@{ shape: rect, label: "*Solution Component*
**Unity Catalog Server**"}
15@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Unity Catalog Server**"}
16@{ shape: processes, label: "*Solution Component*
**Provision Governance Action Process for UnityCatalogFunction**"}
17@{ shape: processes, label: "*Solution Component*
**Create and Survey Governance Action Process for Unity Catalog Server**"}
18@{ shape: subproc, label: "*Solution Component*
**Delete an OSS Unity Catalog Server from Open Metadata**"}
19@{ shape: subproc, label: "*Solution Component*
**Print Survey Report**"}
20@{ shape: processes, label: "*Solution Component*
**Delete with Template Governance Action Process for Unity Catalog Server**"}
21@{ shape: rect, label: "*Solution Component*
**Databricks Unity Catalog Server**"}
22@{ shape: subproc, label: "*Solution Component*
**Survey Unity Catalog Volume**"}
23@{ shape: processes, label: "*Solution Component*
**Provision Governance Action Process for UnityCatalogSchema**"}
24@{ shape: subproc, label: "*Solution Component*
**Survey Unity Catalog Server**"}
25@{ shape: processes, label: "*Solution Component*
**Create and catalog Governance Action Process for Databricks Unity Catalog Server**"}
26@{ shape: processes, label: "*Solution Component*
**Provision Governance Action Process for UnityCatalogTable**"}
27@{ shape: subproc, label: "*Solution Component*
**Delete a Databricks Unity Catalog Server from Open Metadata**"}
28@{ shape: subproc, label: "*Solution Component*
**Survey Unity Catalog Schema**"}
2==>|"step 1,
[Solution Linking Wire]"|27
9==>|"delete Databricks Unity Catalog Server,
[Solution Component Actor]"|2
3==>|"handoff,
[Solution Linking Wire]"|8
10==>|"configures,
[Solution Linking Wire]"|3
3==>|"Catalog Resource,
[Solution Linking Wire]"|14
4==>|"works with,
[Solution Linking Wire]"|14
9==>|"requests survey,
[Solution Component Actor]"|5
5==>|"step 2,
[Solution Linking Wire]"|24
5==>|"step 1,
[Solution Linking Wire]"|11
5==>|"step 3,
[Solution Linking Wire]"|19
9==>|"provision asset,
[Solution Component Actor]"|6
6==>|"step 1,
[Solution Linking Wire]"|12
15==>|"step 1,
[Solution Linking Wire]"|7
17==>|"step 1,
[Solution Linking Wire]"|7
8==>|"Catalog Resource,
[Solution Linking Wire]"|14
15==>|"step 2,
[Solution Linking Wire]"|10
25==>|"step 2,
[Solution Linking Wire]"|10
25==>|"step 1,
[Solution Linking Wire]"|11
26==>|"step 1,
[Solution Linking Wire]"|12
23==>|"step 1,
[Solution Linking Wire]"|12
13==>|"step 1,
[Solution Linking Wire]"|12
12==>|"works with,
[Solution Linking Wire]"|14
16==>|"step 1,
[Solution Linking Wire]"|12
9==>|"provision asset,
[Solution Component Actor]"|13
22==>|"works with,
[Solution Linking Wire]"|14
28==>|"works with,
[Solution Linking Wire]"|14
24==>|"works with,
[Solution Linking Wire]"|14
9==>|"requests catalog,
[Solution Component Actor]"|15
9==>|"provision asset,
[Solution Component Actor]"|16
17==>|"step 2,
[Solution Linking Wire]"|24
17==>|"step 3,
[Solution Linking Wire]"|19
9==>|"requests survey,
[Solution Component Actor]"|17
20==>|"step 1,
[Solution Linking Wire]"|18
9==>|"delete Unity Catalog Server,
[Solution Component Actor]"|20
9==>|"provision asset,
[Solution Component Actor]"|23
9==>|"requests catalog,
[Solution Component Actor]"|25
9==>|"provision asset,
[Solution Component Actor]"|26
end
style 22 color:#000000, fill:#DDA0DD, stroke:#000000
style 23 color:#000000, fill:#DDA0DD, stroke:#000000
style 24 color:#000000, fill:#DDA0DD, stroke:#000000
style 25 color:#000000, fill:#DDA0DD, stroke:#000000
style 26 color:#000000, fill:#DDA0DD, stroke:#000000
style 27 color:#000000, fill:#DDA0DD, stroke:#000000
style 28 color:#000000, fill:#DDA0DD, stroke:#000000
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
style 3 color:#000000, fill:#DDA0DD, stroke:#000000
style 4 color:#000000, fill:#DDA0DD, stroke:#000000
style 5 color:#000000, fill:#DDA0DD, stroke:#000000
style 6 color:#000000, fill:#DDA0DD, stroke:#000000
style 7 color:#000000, fill:#DDA0DD, stroke:#000000
style 8 color:#000000, fill:#DDA0DD, stroke:#000000
style 9 color:#000000, fill:#FFE599, stroke:#000000
style 20 color:#000000, fill:#DDA0DD, stroke:#000000
style 21 color:#000000, fill:#DDA0DD, stroke:#000000
click 22 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 23 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 24 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 25 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 26 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 27 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 28 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 10 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 11 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 12 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 13 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 14 "https://github.com/unitycatalog/unitycatalog" "Click for more documentation" _blank
click 15 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 16 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 17 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 18 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 19 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 2 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 3 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 4 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 5 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 6 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 7 "https://egeria-project.org/concepts/governance-action-type/" "Click for more documentation" _blank
click 8 "https://egeria-project.org/concepts/integration-connector/" "Click for more documentation" _blank
click 20 "https://egeria-project.org/egeria-solutions/leveraging-unity-catalog/overview/" "Click for more documentation" _blank
click 21 "https://github.com/unitycatalog/unitycatalog" "Click for more documentation" _blank
```
> Unity Catalog Content Pack: Solution blueprint supporting the exchange of metadata between the open metadata ecosystem and Unity Catalog (UC). (Extracted from 6.4-SNAPSHOT)
