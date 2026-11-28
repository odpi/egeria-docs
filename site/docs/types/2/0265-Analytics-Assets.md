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

--8<-- "snippets/abbr.md"