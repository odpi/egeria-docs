---
hide:
- toc
---

<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# Survey Report

A *survey report* contains one or more sets of related properties that a [survey action service](/concepts/survey-action-service) has discovered about a resource, its metadata, structure and/or content. These are stored in a set of [annotations](#annotations) linked off of the survey report.

The survey report is attached to the [asset](/concepts/asset) for the [digital resource](/concepts/digital-resource) that was analysed.  Over time, the survey reports show how the digital resource's contents are changing.

The survey report and its annotations are [anchored](/features/anchor-management/overview) to the asset that the report describes.  Deleting the asset deletes its survey reports and their annotations.  Deleting a survey report on its own leaves the annotations behind, because later surveys may have reported them too (see [Reusing annotations](#reusing-annotations)).  Before release 6.2, each annotation was anchored to the survey report that created it, and was deleted with that report.

![Asset with survey reports](/frameworks/osf/asset-to-survey-reports.svg)

For surveys running in Egeria's [Engine Host](/concepts/engine-host) a survey report is created in the open metadata repository by the [Survey Action OMES](/services/omes/survey-action/overview) when it creates a new survey action service instance. The survey action service can retrieve information about the survey report through the [survey context](/guides/developer/survey-action-services/overview).

##  Annotations

---8<-- "snippets/concepts/annotation-intro.md"

### Reusing annotations

Surveying a resource again finds many of the same things.  Instead of adding a new set of annotations each time, a survey updates the annotation that already records each finding.  As a result, each finding about a resource is stored once, it holds the latest results, and it is linked to every survey report that made it.

A finding is identified by three things:

* the open metadata type of the annotation, such as *ResourceMeasureAnnotation*;
* its *annotationType* and *annotationSubject* properties.  The *annotationType* says what kind of finding it is, such as `Table Measurements`.  The *annotationSubject* says what was measured, or the value being proposed, such as the name of the table;
* the element that the annotation describes, through the [*AssociatedAnnotation*](/types/6/0610-Annotations) relationship.  This is usually the asset the report describes, but it may be an element within it, such as a column of a table.

The other properties record the results of the measurement, so they are not compared.

When an annotation is added to a survey report, the annotations that already describe the same element are checked first:

* **A match is updated and reused.**  The supplied properties are merged into the existing annotation, so a property that is not supplied keeps its value.  An annotation added through the [Data Discovery API](/services/omvs/data-discovery/overview/#adding-annotations-from-an-external-survey-engine) can replace the existing properties instead, by setting `mergeUpdate` to `false`.  The annotation keeps its *qualifiedName*, so it still records the survey that first made the finding.  It is linked to the new survey report through the [*ReportedAnnotation*](/types/6/0610-Annotations) relationship, and its unique identifier is returned.
* **Duplicates are merged.**  If several annotations match, the oldest is kept and updated.  The survey reports of the others are linked to it, and the others are deleted.  This cleans up duplicates left by surveys from before release 6.2 the next time the asset is surveyed.
* **An annotation without a subject is adopted.**  Annotations created before release 6.4 have no *annotationSubject*.  If nothing matches, and the new annotation has an *annotationSubject*, the oldest annotation of the same type and *annotationType* with no *annotationSubject* is updated and reused instead.  It takes the new subject.  Only one is adopted for each new annotation, since the others may record the findings for other subjects.
* **Otherwise a new annotation is created.**  It is anchored to the element the survey report describes, and linked to its report and its described element.

The *ReportedAnnotation* relationship from the survey report to the annotation is labelled with what the survey found: `new` if it created the annotation, `changed` if it reused the annotation and found something different from before, and `unchanged` if it found the same thing.  The time of the measurement, the annotation's names and description, and its effective dates are not compared.  A survey report therefore shows what changed since the survey before it.

Each annotation also records when, and how completely, it was measured.  The *measurementTime* is the time the measurement was last made, and the *measurementState* says whether it was made and what it found: `measured`, `nothing found`, `not measured`, `not applicable` or `failed`.  If they are not supplied, the *measurementTime* is set to the time the annotation is added to the survey report and the *measurementState* to `measured`.  The *measurementScope* records how much of the data was measured, such as a 10% sample or a full survey.

The anchor is the survey report's own anchor.  If the survey report is its own anchor, the anchor is the element it is linked to through the [*ReportSubject*](/types/2/0239-Reports) relationship.

A survey that makes several findings of the same type and *annotationType* about one element gives each a different *annotationSubject*.  Egeria's own surveys use these subjects, and an external survey engine should follow the same conventions so that the two add to the same annotations:

| Annotation type                    | annotationSubject                                                                          |
|------------------------------------|--------------------------------------------------------------------------------------------|
| ClassificationAnnotation           | The name of the classification that is proposed.                                           |
| RelationshipAdviceAnnotation       | The name of the relationship type that is proposed.                                        |
| ResourceMeasureAnnotation          | The name of the schema, table or other element that was measured.                          |
| ResourceProfileAnnotation          | The name of the schema, table, column or other element that was profiled.                  |
| ResourceProfileLogAnnotation       | The name of the schema, table or other element whose profile is in the log.                |
| FingerprintAnnotation              | The fingerprint algorithm.                                                                 |
| DataClassAnnotation                | The data class that is proposed.                                                           |
| QualityAnnotation                  | The quality dimension.                                                                     |
| SchemaAnalysisAnnotation           | The name of the schema.                                                                    |
| ResourcePhysicalStatusAnnotation   | None.                                                                                      |
| DataGrainAnnotation                | The granularity basis.                                                                     |
| RequestForAction                   | The element to act on.                                                                     |
| DirectoryStructureAnnotation       | The layout standard.                                                                       |
| PathViolationAnnotation            | The canonical path name of the file or directory that breaks the layout standard.          |

When several of these findings are made about the same element, such as the measurements of each table in a database that are all attached to the database's asset, the subject also includes the name of what distinguishes them.

The same rules apply to surveys run by the [Open Survey Framework](/frameworks/osf/overview) and to annotations added by an external survey engine through the [Data Discovery API](/services/omvs/data-discovery/overview/#adding-annotations-from-an-external-survey-engine).  An external survey engine and Egeria's own survey action services can therefore survey the same resource and add to the same set of annotations.


!!! education "Further information"
    [Metadata Discovery and Stewardship](/features/metadata-discovery/overview)

--8<-- "snippets/abbr.md"
