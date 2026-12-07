<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

An *annotation* describes one or more related properties about a [digital resource](/concepts/digital-resource). Some annotations refer to the entire digital resource and others refer to a data field within the digital resource.   The annotations that describe a single data field are called *data field annotations*.

![Structure of survey reports](/frameworks/osf/survey-report-structure.svg)

The annotation types defined in the [Open Survey Framework (OSF)](/frameworks/osf/overview) are as follows:

* [Schema Analysis Annotation](/features/metadata-discovery/overview/#schema-extraction) - document the structure of the data (schema) inside the asset.
* [Directory Structure Annotation](/types/6/0615-Schema-Extraction/#directorystructureannotation-entity) - documents the layout of the files and directories beneath a directory, and how well they conform to the directory's layout standard.
* [Resource Profile Annotation](/features/metadata-discovery/overview/#resource-profiling) - Capture the characteristics of the data values stored in a specific data field in a data source.
* [Resource Profile Log Annotation](/features/metadata-discovery/overview/#resource-profiling) - Capture the names of the log files where profile characteristics of the data values stored in a specific data field.  This is used when the profile results are too large to store in open metadata.
* [Fingerprint Annotation](/features/metadata-discovery/overview/#resource-profiling) - Capture the characteristics of the data values stored in a specific data field or the whole digital resource and express it as a single value.
* [Data Class Annotation](/features/metadata-discovery/overview/#data-class-discovery) - Captures a recommendation of which data class this data field closely represents.
* [Data Grain Annotation](/types/6/0626-Data-Grain-Discovery/#datagrainannotation-entity) - Captures an assessment of how well a data grain matches the values stored in a data row or object of the digital resource.
* [Semantic Annotation](/features/metadata-discovery/overview/#semantic-discovery) - documents suggested meanings for this data based on the values and name of the field.
* [Classification Annotation](/features/metadata-discovery/overview/#classification-discovery) - Captures a recommendation of which classifications to attach to this asset.  It can be made at the asset or data field level.
* [Quality Annotation](/features/metadata-discovery/overview/#calculating-quality-scores) - document calculated quality scores on different dimensions.
* [Relationship Advice Annotation](/features/metadata-discovery/overview/#relationship-discovery) - document a recommended relationship that should be established with the asset.
* [Resource Measurement Annotation](/features/metadata-discovery/overview/#capturing-measurements) - collect arbitrary properties about a digital resource.
* [Resource Physical Status Annotation](/features/metadata-discovery/overview/#capturing-measurements) - documents the physical characteristics of a data source asset.
* [Security Finding Annotation](/types/6/0665-Security-Annotations/#securityfindingannotation-entity) - documents a weakness found in a digital resource by a security test, such as a vulnerability scan or a penetration test, with its severity, where it was found and how to fix it.
* [Vulnerability Annotation](/types/6/0665-Security-Annotations/#vulnerabilityannotation-entity) - a kind of security finding annotation that documents a known vulnerability in the software used by a digital resource, with the affected package and the versions that fix it.
* [Penetration Test Finding Annotation](/types/6/0665-Security-Annotations/#penetrationtestfindingannotation-entity) - a kind of security finding annotation that documents a weakness a penetration test was able to exploit, how it was exploited and what was gained.
* [Security Posture Annotation](/types/6/0665-Security-Annotations/#securitypostureannotation-entity) - a kind of resource measurement annotation that summarizes the findings and coverage of one run of a security test.
* [Code Analysis Annotation](/types/6/0680-Code-Analysis/#codeanalysisannotation-entity) - documents the content of the code in a source code repository, such as one in GitHub.
* [Contributor Analysis Annotation](/types/6/0680-Code-Analysis/#contributoranalysisannotation-entity) - documents the level of activity around a source code repository, such as one in GitHub.
* [Request for Action Annotation](/features/metadata-discovery/overview/#requesting-stewardship-action) - used to trigger governance and stewardship actions.
* [Path Violation Annotation](/types/6/0690-Request-For-Action/#pathviolationannotation-entity) - a kind of request for action annotation that identifies a file or directory that breaks the layout standard for its parent directory.

??? education "Open Metadata Types for Annotations"

    The open metadata types for annotations are described in [Area 6](/types/6).

    The main entity type is called [Annotation](/types/6/0610-Annotations).  It is extended by *DataFieldAnnotation* to distinguish annotations that refer, primarily to a data field. Other more specialist annotations extend these two basic annotation types.

