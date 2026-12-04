<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Egeria's Open Lineage Facets

The [Open Lineage standard](https://github.com/OpenLineage/OpenLineage/blob/main/spec/OpenLineage.md) lets any producer add its own *custom facets* to an event, alongside the standard ones.  A custom facet is keyed `{prefix}_{name}`, and it carries a `_schemaURL` that points to an immutable, versioned JSON schema describing it.

Egeria defines four custom run facets.  They use the `egeria` prefix, and their schemas are published here:

| Facet key                       | Schema                                                                                                  | Purpose                                                                                     |
|---------------------------------|---------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| `egeria_governanceAction`       | [EgeriaGovernanceActionRunFacet.json](/openlineage/facets/1-0-0/EgeriaGovernanceActionRunFacet.json)             | Describes the Egeria governance action (engine action) that a run represents.              |
| `egeria_informationSupplyChain` | [EgeriaInformationSupplyChainRunFacet.json](/openlineage/facets/1-1-0/EgeriaInformationSupplyChainRunFacet.json) | Names the [information supply chains](/concepts/information-supply-chain) that a run is part of. |
| `egeria_runRetry`               | [EgeriaRunRetryRunFacet.json](/openlineage/facets/1-0-0/EgeriaRunRetryRunFacet.json)                             | Says that a run is another attempt at an earlier run, and which earlier results it replaces. |
| `egeria_parametricSweep`        | [EgeriaParametricSweepRunFacet.json](/openlineage/facets/1-0-0/EgeriaParametricSweepRunFacet.json)               | Says which parameter study a run belongs to, and which design point it evaluates.           |

Published schema versions are never changed.  A change to a facet is published as a new version in a new folder, and the version is part of each facet's `_schemaURL`.


## egeria_governanceAction

The [Governance Action Open Lineage integration connector](/egeria-solutions/leveraging-open-lineage/overview/#the-open-lineage-connectors) adds this facet to the run of every Open Lineage event that it creates from an [engine action](/concepts/engine-action).  It links the run back to the governance action that produced it.

| Property                   | Description                                                                                                |
|----------------------------|------------------------------------------------------------------------------------------------------------|
| `iscQualifiedName`         | Qualified name of the information supply chain that the governance action is part of.                      |
| `engineActionGUID`         | Unique identifier of the engine action that describes this run.                                            |
| `governanceEngineName`     | Name of the governance engine that ran the governance action.                                              |
| `requestType`              | Request type that selected the governance service.                                                         |
| `governanceActionTypeName` | Name of the governance action type that the engine action was created from.                                |
| `processName`              | Qualified name of the governance action process instance that the engine action is part of.                |
| `processStepName`          | Qualified name of the governance action process step that the engine action implements.                    |

Schema URL: `https://egeria-project.org/openlineage/facets/1-0-0/EgeriaGovernanceActionRunFacet.json#/$defs/EgeriaGovernanceActionRunFacet`

```json
"egeria_governanceAction": {
  "_producer": "https://egeria-project.org/",
  "_schemaURL": "https://egeria-project.org/openlineage/facets/1-0-0/EgeriaGovernanceActionRunFacet.json#/$defs/EgeriaGovernanceActionRunFacet",
  "iscQualifiedName": "InformationSupplyChain::Orders",
  "engineActionGUID": "d46e465b-d358-4d32-83d4-df660ff614dd",
  "governanceEngineName": "EgeriaGovernance",
  "requestType": "provision-tabular-data-set",
  "governanceActionTypeName": "Egeria:GovernanceActionType:provision-tabular-data-set",
  "processName": "Orders provisioning",
  "processStepName": "Copy orders"
}
```

When the Open Lineage Cataloguer receives an event with this facet, it uses `processName` and `processStepName` to find the elements behind the run:

* The job is catalogued as the **GovernanceActionProcess** that governs the process instance.  This is the same element that provisioning services connect their own lineage to, so the lineage from every run of the process meets there.
* The *RunMetrics* classification is kept on the **GovernanceActionProcessStep**, because each step of a process runs separately.
* The **GovernanceActionProcessInstance** represents this particular run.

The [Lovelace](/egeria-solutions/leveraging-open-lineage/overview/#analysing-the-log-store-the-lovelace-services) analysis services also use this facet to find the process step that a governance action run belongs to.


## egeria_informationSupplyChain

Any producer can add this facet to a run to say which information supply chains the run belongs to.  For example, an Apache Airflow DAG that implements part of a supply chain can add it to its runs - see [Leveraging Apache Airflow](/egeria-solutions/leveraging-apache-airflow/overview/#adding-the-facet-in-airflow).  A run can move data along more than one supply chain - for example, a job that publishes a data set that several supply chains consume - so the facet can name several.

| Property            | Description                                                                                                       |
|---------------------|-------------------------------------------------------------------------------------------------------------------|
| `iscQualifiedName`  | Qualified name of the information supply chain that the run is part of.                                          |
| `iscQualifiedNames` | Qualified names of the information supply chains that the run is part of, when it is part of several.  Added in 1-1-0. |

At least one of the two must be present.  If both are, they are combined.

Schema URL: `https://egeria-project.org/openlineage/facets/1-1-0/EgeriaInformationSupplyChainRunFacet.json#/$defs/EgeriaInformationSupplyChainRunFacet`

```json
"egeria_informationSupplyChain": {
  "_producer": "https://example.com/producer",
  "_schemaURL": "https://egeria-project.org/openlineage/facets/1-1-0/EgeriaInformationSupplyChainRunFacet.json#/$defs/EgeriaInformationSupplyChainRunFacet",
  "iscQualifiedName": "InformationSupplyChain::Orders"
}
```

```json
"egeria_informationSupplyChain": {
  "_producer": "https://example.com/producer",
  "_schemaURL": "https://egeria-project.org/openlineage/facets/1-1-0/EgeriaInformationSupplyChainRunFacet.json#/$defs/EgeriaInformationSupplyChainRunFacet",
  "iscQualifiedNames": ["InformationSupplyChain::Orders", "InformationSupplyChain::Invoicing"]
}
```

The Open Lineage Cataloguer tags the lineage relationships that it creates from the event (for example *DataFlow* and *DataMapping*) with these information supply chains.  The lineage relationships are multi-link, so it creates each relationship once for each supply chain.  It does the same when it links a physical data asset to its abstractions with *DataSetContent*.  If a run has no `egeria_informationSupplyChain` facet, the cataloguer uses the `iscQualifiedName` from the `egeria_governanceAction` facet, if one is present.

[Version 1-0-0](/openlineage/facets/1-0-0/EgeriaInformationSupplyChainRunFacet.json) of this facet has `iscQualifiedName` only.  Events that use it are still accepted.


## egeria_runRetry

Any producer can add this facet to a run that is another attempt at the work of an earlier run: a retry after a failure, a restart from a checkpoint, or a restatement of results.

| Property             | Description                                                                                                                             |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| `priorRunId`         | Run id of the earlier run that this run is another attempt at.                                                                          |
| `priorJobNamespace`  | Namespace of the job of the earlier run.  Only needed when it is not the job of this run.                                               |
| `priorJobName`       | Name of the job of the earlier run.  Only needed when it is not the job of this run.                                                    |
| `attempt`            | Number of this attempt.  The first attempt is 1, so the first retry is 2.                                                               |
| `reason`             | Reason for the new attempt.                                                                                                             |
| `supersededDatasets` | The datasets written by earlier runs that this run's results replace.  Each has a `namespace` and `name`, and may have its own `reason`. |

Schema URL: `https://egeria-project.org/openlineage/facets/1-0-0/EgeriaRunRetryRunFacet.json#/$defs/EgeriaRunRetryRunFacet`

```json
"egeria_runRetry": {
  "_producer": "https://example.com/producer",
  "_schemaURL": "https://egeria-project.org/openlineage/facets/1-0-0/EgeriaRunRetryRunFacet.json#/$defs/EgeriaRunRetryRunFacet",
  "priorRunId": "0190a8f2-3c4d-7e5f-8a9b-0c1d2e3f4a5b",
  "attempt": 2,
  "reason": "non-convergence after 500 iterations",
  "supersededDatasets": [
    { "namespace": "file", "name": "/studies/thickness/17/attempt-1/results.h5" }
  ]
}
```

When the Open Lineage Cataloguer receives an event with this facet:

* It records the prior run, attempt and reason in the *additionalProperties* of the run, if runs are catalogued.
* If both runs are catalogued, it links the earlier run to this run with a *ControlFlow* relationship whose *guard* is `RETRY`.
* When the run's `COMPLETE` event arrives, it attaches the [*Superseded*](/types/2/0265-Analytics-Assets/#superseded-classification) classification to the element that represents each of the `supersededDatasets`.  A retry that fails supersedes nothing.

See [Retries, superseded results and parameter studies](/egeria-solutions/leveraging-open-lineage/overview/#retries-superseded-results-and-parameter-studies).


## egeria_parametricSweep

Any producer can add this facet to a run that evaluates one design point of a parameter study - a set of runs of the same job that each use a different combination of parameter values.

| Property           | Description                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| `sweepName`        | Name of the parameter study.  Runs in the same job namespace that give the same name belong to the same study. |
| `sweepDescription` | Description of the parameter study.                                         |
| `designPoint`      | Identifier of the design point, within the study, that this run evaluates.  |
| `parameters`       | The parameter values for this design point, as a map of parameter name to value. |

Schema URL: `https://egeria-project.org/openlineage/facets/1-0-0/EgeriaParametricSweepRunFacet.json#/$defs/EgeriaParametricSweepRunFacet`

```json
"egeria_parametricSweep": {
  "_producer": "https://example.com/producer",
  "_schemaURL": "https://egeria-project.org/openlineage/facets/1-0-0/EgeriaParametricSweepRunFacet.json#/$defs/EgeriaParametricSweepRunFacet",
  "sweepName": "thickness study",
  "designPoint": "17",
  "parameters": { "thickness": "1.2", "angle": "45" }
}
```

The Open Lineage Cataloguer creates a [*ParametricSweep*](/types/2/0265-Analytics-Assets) collection for the study and adds the run to it, or the job's process if runs are not catalogued.  The parameter values are recorded with the run, along with those from the standard `executionParameters` run facet.


## Using a producer's own facets

A producer that already adds facets of its own with the same properties as `egeria_runRetry` or `egeria_parametricSweep` does not need to change.  List the names of its facets in the `runRetryFacetNames` and `parametricSweepFacetNames` configuration properties of the Open Lineage Cataloguer.  Egeria's facet is used if a run has both.


## Related information

* [Leveraging Open Lineage](/egeria-solutions/leveraging-open-lineage/overview) - how Egeria receives, stores, catalogues and analyses Open Lineage events.
* [Open Lineage naming conventions](https://openlineage.io/docs/spec/naming/) - the rules for dataset and job namespaces and names, which Egeria follows.  Elements that only exist in open metadata use the `egeria` namespace.
* [Open Lineage specification](https://github.com/OpenLineage/OpenLineage/blob/main/spec/OpenLineage.md) - including the rules for custom facets.

--8<-- "snippets/abbr.md"
