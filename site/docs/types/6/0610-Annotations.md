<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0610 Annotations

An annotation captures specific discovered characteristics of a real-world digital resource.

Annotations are created by the analysis steps in the survey action service.
The attributes of the annotation capture the details of the analysis.
There are subclasses of Annotation to capture additional details.
Each annotation is linked to the report it was generated from.
It also links to other elements that the annotation relates to.
Strings are used in many of the attributes to keep the model open
for capturing analysis from third-party tools.

![UML](0610-Annotations.svg)

## Annotation entity

The *Annotation* entity inherits from [*AuthoredReferenceable*](/types/0/0010-Base-Model) and adds the following attributes:

* *annotationType* - descriptive string that acts as an identifier for the specific annotation type.  This is a simple means to sub-type any one of the annotation subclasses.
* *annotationSubject* - identifying information for what was measured, or the value being proposed, such as the name of the table that was measured or the classification that is proposed.  It distinguishes annotations with the same *annotationType* that describe the same element.
* *measurementScope* - how much of the data was measured, for example, a 10% sample or a full survey.
* *measurementState* - whether the measurement was made, and what it found.  The standard values are `measured`, `nothing found`, `not measured`, `not applicable` and `failed`.  They are defined as [valid metadata values](/guides/planning/valid-values/overview) for the *measurementState* property.
* *measurementTime* - the time that the measurement was last made.
* *summary* - a human-readable string to describe the annotation.
* *confidence* - an indicator of the certainty that the annotation is correct.
* *expression* - this attribute is used to provide more detail on how the asset is related to the annotation.
* *explanation* - another description field to assist human analysts reviewing the analysis results.
* *analysisStep* - identifier of the step in the survey action service that detected the annotation.
* *jsonProperties* - the properties that were used to initiate the survey action service.
* *additionalProperties* - additional properties published by the survey action service.
* *sampleSize* - Count of elements in the sample.
* *samplePercent* - Percentage of total elements in the sample.
* *samplingMethod* - Description of the technique used to create the sample.
* *units* - The units of measure used in the data value.
* *absoluteUncertainty* - The range of variation in the accuracy of the measurement expressed in the units of the measurement.
* *relativeUncertainty* - The range of variation in the accuracy of the measurement expressed as a percentage.

The *annotationType*, *annotationSubject* and the element that the annotation describes (through the [*AssociatedAnnotation*](#associatedannotation-relationship) relationship) identify the finding that the annotation records.  When a later survey makes the same finding, the existing annotation is updated with the new results rather than a new annotation created.  See [Reusing annotations](/concepts/survey-report/#reusing-annotations).

The types that follow provide more specialized annotations.

* **[0615 Schema Extraction](0615-Schema-Extraction.md)**
* **[0620 Resource Profiling](0620-Resource-Profiling.md)**
* **[0625 Data Class Discovery](0625-Data-Class-Discovery.md)**
* **[0630 Semantic Discovery](0630-Semantic-Discovery.md)**
* **[0635 Classification Discovery](0635-Classification-Discovery.md)**
* **[0640 Quality Scores](0640-Quality-Scores.md)**
* **[0650 Relationship Discovery](0650-Relationship-Discovery.md)**
* **[0660 Measurements](0660-Resource-Measures.md)**
* **[0665 Security Annotations](0665-Security-Annotations.md)**
* **[0680 Code Analysis](0680-Code-Analysis.md)**
* **[0690 Request for Action](0690-Request-For-Action.md)**

## DataFieldAnnotation entity

The *DataFieldAnnotation* type is used as a marker to indicate that the annotations that inherit from it will typically refer to a single schema attribute (data field) rather than the whole resource.

* *dataType* - The name of a primitive data type.
* *matchingValues* - Count of values that match the data class specification.
* *nonMatchingValues* - Count of values that do not match the data class specification.

## ReportedAnnotation relationship

The *ReportedAnnotation* relationship links an annotation to the [*SurveyReport*](/types/6/0603-Survey-Reports) entities.  It is used with [survey action services](/concepts/survey-action-service).  The annotation is created by the first survey that makes the finding it records.  When a later survey makes the same finding, the annotation is updated with the new results and a new *ReportedAnnotation* relationship links it to the later survey report.  The survey reports linked to an annotation therefore show every survey that made the finding.

The *label* of the relationship records what that survey found:

* `new` - the survey made a finding that had not been made before, so it created the annotation.
* `changed` - the finding had been made before, and this survey found something different.
* `unchanged` - the finding had been made before, and this survey found the same thing.

The label is set when the annotation is added to the survey report, and replaces any label supplied by the caller.  The annotation's *measurementTime*, names, description and effective dates are not part of what was found, so a difference in these alone is `unchanged`.  A relationship created before release 6.4 has no label.

## AssociatedAnnotation relationship

The *AssociatedAnnotation* relationship links an annotation to an element that it describes.

## AnnotationExtension relationship

The *AnnotationExtension* relationship allows an annotation from a later run of the survey action service to add information to an annotation from a previous run.

## AnnotationMatch relationship

The link between an annotation and the matching element, such as a data class, data grain, or glossary term.

* *method* - Method used to identify data class.
* *threshold* - What was the percentage of matching values used to determine that the data class matched.

--8<-- "snippets/abbr.md"