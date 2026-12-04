<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0265 Analytics Assets

The term *Analytics* is use here to describe processing that is trained and operated using data.  [Analytical Development Assets](/types/2/0285-Analytics-Development-Assets) cover the training process.  The assets below describe the deployed and running components.

![UML](0265-Analytics-Assets.svg)

## DeployedAnalyticsModel entity

The *DeployedAnalyticsModel* entity describes an Analytics Model that is deployed into one or more IT infrastructure environments.  It is a type of [DeployedSoftwareComponent](/types/2/0215-Software-Components).

## AnalyticsModelRun entity

The *AnalyticsModelRun* entity describes an invocation of a deployed Analytics Model.  It is a type of [TransientEmbeddedProcess](/types/2/0215-Software-Components).

An *AnalyticsModelRun* entity is typically linked to its *DeployedAnalyticsModel* entity using the [ProcessHierarchy](/types/2/0215-Software-Components) relationship.

## ParametricSweep entity

The *ParametricSweep* entity describes a collection of runs of the same processing, such as an analytics model, where each run uses a different combination of parameter values.  It is used to explore how the results vary across the range of values.  It is a type of [Collection](/types/0/0021-Collections) and adds no attributes of its own.

The runs in the sweep, such as *AnalyticsModelRun* entities, are linked to the *ParametricSweep* entity using the [CollectionMembership](/types/0/0021-Collections) relationship.  The parameter values used by each run can be recorded using [DataValue](/types/2/0208-Data-Values) entities linked to the run with the *ProcessingVariable* relationship.

## Content produced and used by analytics

The types that follow describe the files and directories that analytics work, such as simulation and model training, produces and consumes.  They record that content has been replaced, what part it plays in the work, that it was sealed and whether it has changed since, and whether it could be produced again.  They can be used with any [Referenceable](/types/0/0010-Base-Model/#referenceable-entity), not only with analytics assets.

## Superseded classification

The *Superseded* classification identifies that the Referenceable entity it is attached to describes something that has been replaced - for example, the results from a failed run of a simulation that has since been re-run.  The entity is retained, with its relationships, so that the history is not lost.  The time when it was superseded is the start of the classification's effectivity (*effectiveFrom*).

* *supersededBy* - Unique identifier of the element that replaces this one, or that is responsible for replacing it (such as the process run that produced the new results).
* *reason* - Why the element was superseded.

A query that should only return current elements lists *Superseded* in its `skipClassifiedElements` option.  This option is also honoured when a lineage graph is retrieved: the graph stops at a superseded element.

!!! info "Further information on the use of Superseded"
    * The classification is attached, updated and removed through the [Classification Explorer API](/services/omvs/classification-explorer/overview).
    * The [Open Lineage Cataloguer](/egeria-solutions/leveraging-open-lineage/overview/#retries-superseded-results-and-parameter-studies) attaches it to the datasets that a retried run replaces.

## ContentRelevance classification

The *ContentRelevance* classification records the part that the Referenceable entity it is attached to plays in the work it belongs to.  Real directory trees are dominated by scratch files, logs, checkpoints and backups, and these distort every count and crowd every search result.  With this classification, a query can leave them out, and say how many it left out.

* *relevanceClass* - The part the element plays.  The values supplied in the [Core Content Pack](/content-packs/core-content-pack/overview) are listed below; they are [valid metadata values](/guides/planning/valid-values/overview), so an organization can add its own.
* *basis* - Why this relevance class was chosen: for example, the name of the rule that assigned it, or a steward's reasoning.
* *confidence* - How confident the assigner is that the relevance class is right, from 0 to 100.

| Relevance class | Meaning |
|---|---|
| `primary` | The content that the work exists to produce or to hold. |
| `supporting` | Content that explains or accompanies the primary content, such as documentation and notices. |
| `intermediate` | Content written part way through a piece of work, such as checkpoints and restart files. |
| `scratch` | Temporary content that has no value once the work is finished. |
| `derived` | Content calculated from the primary content, such as plots and reports. |
| `generated` | Content produced as a by-product of running a tool, such as logs and compiled code. |
| `archive` | A backup, copy or archive of other content. |
| `audit` | A write-once record of what happened, such as an audit trail or a signature. |
| `unknown` | The content has been assessed and its relevance could not be decided. |

A query lists the relevance classes that it does not want in its `skipContentRelevanceClasses` option.  The elements in those classes are left out of the results, and the response's `hiddenElementCounts` says how many elements of each listed class matched the query and were left out - across the whole result set, not just the page returned - so hiding is never silent.

* The option is honoured by the searches (by search string, by search conditions, and within an anchor domain or anchor scope) and by the lineage graph.  A lineage graph stops at a hidden element; it counts each element that it stops at.  The elements that are only reachable through a hidden element are not in the graph and are not counted, whatever their relevance class, so the count is of the places where the graph was cut short.  This is the same behaviour as for [*Superseded*](#superseded-classification) elements.
* An element without the classification is never hidden.
* The counts are of the elements in the repository.  They are not reduced to the elements that the caller is allowed to see.

!!! info "Further information on the use of ContentRelevance"
    * The classification is attached, updated and removed through the [Classification Explorer API](/services/omvs/classification-explorer/overview).
    * The [Data Files Monitor Integration Connector](/egeria-solutions/leveraging-files/overview/#separating-the-content-that-matters-from-the-clutter) assigns it to the files that it catalogues.
    * [*GeneratedTarget*](/types/2/0280-Software-Development-Assets) identifies one particular kind of generated content: the output of a build.

## Sealed classification

The *Sealed* classification is the evidence that the content described by the Referenceable entity it is attached to - a file, or the files in a directory - was sealed: recorded as it was at a point in time, and not expected to change again.  Approved simulation results, a released data set and the inputs to a regulatory submission are examples.

The members of the sealed content are listed in a *manifest*, with the size, last modified time and content hash of each one.  The manifest is a file kept outside the sealed content.  The classification says where it is, and holds its hash, so that neither the content nor the manifest can be changed without it showing.

* *sealedTime* - When the content was sealed.
* *sealedBy* - The person, team or engine that sealed it.
* *manifestReference* - Where to find the manifest.
* *manifestFingerprint* - The hash of the manifest.
* *fingerprintAlgorithm* - The algorithm used for the manifest fingerprint and for the content hashes in the manifest (`SHA-256`).
* *lastVerifiedTime* - When the content was last compared with its manifest.
* *lastVerifiedBy* - The person, team or engine that last compared them.
* *verificationLevel* - How thorough that comparison was: `QUICK` compares the names, sizes and last modified times of the members; `FULL` also compares their content hashes.
* *sealStatus* - What that comparison found, from the [*SealStatus*](#sealstatus-enumeration) enumeration.

A change to sealed content is not routine change.  It is reported as a high severity integrity finding: a *Broken Seal* [*RequestForActionAnnotation*](/types/6/0690-Request-For-Action) linked to the sealed element.

!!! info "Further information on the use of Sealed"
    * The file and folder surveys [seal content and verify it](/egeria-solutions/leveraging-files/overview/#sealing-results-that-must-not-change).
    * The classification can also be attached, updated and removed through the [Classification Explorer API](/services/omvs/classification-explorer/overview), for content that is sealed by another tool.
    * *Sealed* says that the content has not changed.  [*Retention*](/types/4/0422-Governed-Data-Classifications) says how long it must be kept.  The [*fingerprint*](/types/0/0010-Base-Model/#referenceable-entity) of an element is the hash of its content now; the seal is the proof of what it was.

## SealStatus enumeration

The *SealStatus* enumeration records what the last verification of sealed content found.

| Enumeration     | Value | Name           | Description                                                                                                                                 |
|-----------------|-------|----------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| INTACT          | 0     | Intact         | The members of the sealed content are all present and are as they were when the content was sealed.                                         |
| CHANGED         | 1     | Changed        | A member of the sealed content, or the manifest that describes it, is different from when the content was sealed, or a member has been added. |
| MISSING_MEMBERS | 2     | MissingMembers | One or more of the members of the sealed content can not be found.                                                                          |
| NOT_VERIFIED    | 99    | NotVerified    | The sealed content has not been compared with its manifest, or the comparison could not be completed.  This is the default.                 |

It is used in the [*Sealed*](#sealed-classification) classification.

## DerivedData classification

The *DerivedData* classification says that the content described by the Referenceable entity it is attached to was produced by a process, and whether it could be produced again.  Content that can be regenerated does not need the same retention, backup and copies as content that can not, provided that the answer rests on evidence.

* *regenerable* - Whether the content can be produced again, from the [*Regenerability*](#regenerability-enumeration) enumeration.
* *recipeProcessGUID* - The unique identifier of the process that produces the content: its recipe.
* *inputCount* - The number of inputs that the recipe needs.
* *inputsPresent* - The number of those inputs that have been looked for and found.
* *inputsMissing* - The number of those inputs that are known to have gone.
* *inputsNotMeasured* - The number of those inputs that nobody has looked for, or whose absence is reported but not confirmed.
* *regenerationCostHint* - How long it is likely to take to produce the content again, in milliseconds.  It is left unset if there is no measurement to base it on.
* *costHintBasis* - Where the cost hint came from.
* *basis* - What the assessment is based on.

The three counts of inputs add up to *inputCount*.  The content is regenerable only when every input is present; it is not regenerable as soon as one input, or the recipe itself, is known to have gone; otherwise regenerability is not established.

!!! info "Further information on the use of DerivedData"
    * The *Regenerability Assessor* governance action service works the classification out from the [lineage and the physical status of the inputs](/egeria-solutions/leveraging-files/overview/#knowing-what-can-be-regenerated).
    * The classification can also be attached, updated and removed through the [Classification Explorer API](/services/omvs/classification-explorer/overview).  An assessment made by a steward is not replaced by the service.
    * [*ContentRelevance*](#contentrelevance-classification) says what part the content plays in the work it belongs to; its `derived` class is a judgement made from the name of a file.  *DerivedData* is the evidence from lineage.

## Regenerability enumeration

The *Regenerability* enumeration records whether content that was produced by a process can be produced again.

| Enumeration     | Value | Name           | Description                                                                                                                                              |
|-----------------|-------|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| YES             | 0     | Yes            | The process that produces the content is known, and each of its inputs has been looked for and found.                                                    |
| NO              | 1     | No             | The process that produces the content, or one of its inputs, is known to have gone.                                                                      |
| NOT_ESTABLISHED | 99    | NotEstablished | There is not enough evidence to say: the process is not known, or it is not known whether one or more of its inputs are still there.  This is the default. |

It is used in the [*DerivedData*](#deriveddata-classification) classification.

--8<-- "snippets/abbr.md"