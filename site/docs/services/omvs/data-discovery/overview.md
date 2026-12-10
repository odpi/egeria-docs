
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

--8<-- "snippets/content-status/stable.md"

# Data Discovery API

The Data Discovery API provides a REST API to support user interfaces (UIs)
relating to the discovery and analysis of digital resources (assets) and their data.
It enables external survey and analysis engines (such as data quality analysers) to load their findings
into open metadata.

## Key concepts

The Data Discovery API supports the following key concepts:

* **Survey Reports**: Capture the analysis of IT resources and data from a specific run of a survey engine.
* **Annotations**: Individual findings within a survey report. These can be linked to the elements they describe,
  associated with previous runs for trend analysis, or used to trigger governance actions.

## Adding annotations from an external survey engine

An external survey engine, such as one written in Python that uses its own data analysis libraries, can survey a resource that Egeria also surveys.  Both sets of findings are added to one set of [annotations](/concepts/survey-report/#annotations) for the resource.

1. **Create a survey report** for each run of the engine.  For example, you can create a *SurveyReport* through the [Asset Maker API](/services/omvs/asset-maker/overview).  Link it to the asset it describes with the *ReportSubject* relationship (the asset is at end 1).  The report can be anchored to that asset, or be its own anchor.
2. **Add each finding with `POST .../data-discovery/annotations`**, using a `NewAnnotationRequestBody`:
    * Set `parentGUID` to the survey report and `parentRelationshipTypeName` to `ReportedAnnotation`.
    * Set `describedElementGUID` to the element the finding is about, such as a column of a table.  Leave it out if the finding is about the element the survey report describes.
    * Leave out `anchorGUID`.  The annotation is anchored to the element the survey report describes.  The `anchorGUID` is only used if the survey report is its own anchor and has no *ReportSubject*.

    * Set `annotationType` and `annotationSubject` in the properties to identify the finding.  The `annotationSubject` says what was measured or the value being proposed, such as the name of the column or the classification proposed.  Use the same conventions as Egeria's own surveys (see [Reusing annotations](/concepts/survey-report/#reusing-annotations)) so that the two engines add to the same annotations.

    Annotations created this way follow the same rules as those created by Egeria's own survey action services.  First, the annotations that already describe the element are checked for one of the same type with the same `annotationType` and `annotationSubject`.  If there is one, it is updated with the supplied properties, linked to the new report, and its unique identifier is returned.  By default, the supplied properties are merged into its existing properties, so a property that is not supplied keeps its value.  Set `mergeUpdate` to `false` in the request body to replace its properties with the supplied ones instead.  Either way, it keeps its `qualifiedName`.  Duplicates are merged into the oldest match.  If there is no match, a new annotation is created and linked to the report and to the described element.  The `measurementTime` defaults to the time of the request and the `measurementState` to `measured`.  The rules are described in [Reusing annotations](/concepts/survey-report/#reusing-annotations).

    The returned unique identifier may therefore belong to an annotation created by an earlier survey, or by a different survey engine.  Repeating a survey returns the same unique identifiers, and the annotations hold the latest results.

An annotation that is not added to a survey report (that is, `parentRelationshipTypeName` is not `ReportedAnnotation`) is created exactly as requested.  If `describedElementGUID` is set, the annotation is linked to that element.

For example, this request adds a profile of a column to a survey report:

```json
{
  "class" : "NewAnnotationRequestBody",
  "parentGUID" : "<survey report guid>",
  "parentRelationshipTypeName" : "ReportedAnnotation",
  "describedElementGUID" : "<column guid>",
  "mergeUpdate" : true,
  "properties" : {
    "class" : "ResourceProfileAnnotationProperties",
    "qualifiedName" : "MyPythonSurvey::<run id>::profile::<column name>",
    "annotationType" : "Column Profile",
    "annotationSubject" : "<column name>",
    "measurementScope" : "full survey",
    "analysisStep" : "Profile Data",
    "inferredDataType" : "string",
    "valueRangeFrom" : "AA",
    "valueRangeTo" : "ZZ"
  }
}
```

If the same column is profiled again in a later survey, and the request is sent with that survey's report, the same unique identifier is returned, even though the qualified name is different.  The annotation is updated with the new profile.

## Further information

* [Survey Reports and Annotation Concepts](https://egeria-project.org/concepts/survey-report/)

Sample requests for the REST API can be found in [Egeria-api-data-discovery.http](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/view-services/data-discovery/Egeria-api-data-discovery.http).


--8<-- "snippets/abbr.md"
