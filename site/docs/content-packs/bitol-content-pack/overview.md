<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Bitol Content Pack

The *BitolContentPack* configures the integration connectors that work with the [Bitol](https://bitol.io) open standards - the *Open Data Contract Standard (ODCS)* and the *Open Data Product Standard (ODPS)*.  It lets you receive ODCS and ODPS YAML or JSON documents from files and Apache Kafka topics, catalog them in Egeria's [digital product](/concepts/digital-product) catalog as data sharing agreements and digital products, and generate and store the documents for the digital products and agreements that are defined in open metadata.  The connectors are supplied in the *omag-server-platform* distribution.

The content pack is found in the `BitolContentPack.omarchive` file in the `content-packs` directory of the distribution.  It depends on the [Core Content Pack](/content-packs/core-content-pack/overview), which supplies the connector types for the six Bitol connectors and the valid metadata values for the ODCS and ODPS file types (`Open Data Contract Standard (ODCS) File`, `Open Data Product Standard (ODPS) File` and their `JSON File` variants) and for the `bitol.kind` additional property.  It is built by the [core-content-pack :material-github:](https://github.com/odpi/egeria/tree/main/open-metadata-resources/open-metadata-archives/core-content-pack){ target=gh } module.

## How the pieces fit together

The connectors are linked through the integration daemon's Bitol listener mechanism in the same way as the [Open Lineage connectors](/content-packs/open-lineage-content-pack/overview).  The *receivers* read documents from where they are published and pass each one to the Bitol listeners registered in the same [integration daemon](/concepts/integration-daemon).  The two *cataloguers* and the *file store* are listeners: the cataloguers turn each document into open metadata, and the file store writes every document it is given to the file system.  The *document publisher* works in the other direction: it generates documents from the digital products and data sharing agreements in open metadata whenever they change, and passes them to the same listeners, so they reach the file store ready to be committed to a git repository.

A document is only published when its content differs from the last document generated for the same element, so a cataloguer running in the same daemon does not cause an endless exchange of identical documents.  Documents may also be published to the daemon through its REST API (`publish-data-contract` and `publish-data-product`) and through the [Product Manager OMVS](/services/omvs/product-manager/overview), which can also import or generate a document synchronously.

## Integration connectors

The pack defines the *BitolIntegrationGroup* (`Egeria:IntegrationGroup:Bitol`), a dynamic [integration group](/concepts/integration-group).  Each connector runs with its own user and refreshes every 60 minutes.

| Connector | Runs as | Purpose |
|---|---|---|
| BitolFilesReceiverIntegrationConnector | `BitolFilesReceiver` (user `bitolfilesnpa`) | Monitors file directories for ODCS and ODPS documents and publishes the new and changed documents to the Bitol listeners.  It monitors `loading-bay/bitol` by default (the network address of its endpoint), plus any *FileFolder* (such as a git checkout) attached as a `directoryToMonitor` [catalog target](/concepts/catalog-target). |
| BitolEventReceiverIntegrationConnector | `BitolEventReceiver` (user `bitoleventsnpa`) | Receives one complete ODCS or ODPS document per event from the Apache Kafka topics attached as `topicToMonitor` catalog targets.  It has no default topic. |
| BitolDataProductCataloguerIntegrationConnector | `BitolDataProductCataloguer` (user `bitolprodcatnpa`) | Catalogs each ODPS document as a *DigitalProduct* with *SolutionPort*s for its input and output ports, along with its team, support channels and references. |
| BitolDataContractCataloguerIntegrationConnector | `BitolDataContractCataloguer` (user `bitolcontcatnpa`) | Catalogs each ODCS document as an *Agreement* classified as a *DataSharingAgreement*, with its schema, quality rules, service levels, servers and security roles. |
| BitolDocumentPublisherIntegrationConnector | `BitolDocumentPublisher` (user `bitolpubnpa`) | Generates ODPS and ODCS documents from the digital products and data sharing agreements in open metadata whenever they change, and on each refresh for the members of the *DigitalProductCatalog*s attached as `productCatalog` catalog targets.  It needs no endpoint. |
| BitolFileStoreIntegrationConnector | `BitolFileStore` (user `bitolstorenpa`) | Writes every document published in the integration daemon to `distribution-hub/bitol` by default (the network address of its endpoint), or to a directory attached as a `storeDirectory` catalog target.  Each document is stored as `{kind}/{id}/{version}.yaml` (or `.json`), and documents that could not be parsed are kept under `{kind}/unparsed/`. |

The files receiver and the file store also catalog the files they read and write as data assets with the ODCS or ODPS deployed implementation type, linked to the catalogued agreement or digital product as a *Bitol Document* resource.  No catalog targets are attached to any of the connectors in the content pack.

The pack defines no governance engines or technology types of its own.

## Enforcing a data contract

The pack adds the *ODCS Contract Evaluator* governance action service to the *Stewardship* governance engine from the [Core Content Pack](/content-packs/core-content-pack/overview), with the request type `evaluate-data-contract`.  The evaluator checks an asset against its data contract as the contract is catalogued in open metadata.  It does not open the asset's data.  It compares the contract's schema and quality rules with what is already known about the asset: the values and declared fields in the annotations from its [surveys](/concepts/survey-report), and the data values linked to it.

The evaluator finds the contract from the `contract` action target, the `contractGUID` or `contractId` request parameter, or the agreement that the asset - or a folder or data set that it belongs to - is an [agreement item](/types/7/0711-Agreements) of.  Its output [guard](/concepts/guard) is one of:

| Guard | Meaning |
|---|---|
| `contract-passed` | Every check that could be made was passed.  A rule with `warning` or `info` severity that fails is reported, but does not fail the contract. |
| `contract-business-violation` | A measured value breaks a quality rule of `error` severity, or is outside the minimum or maximum that the contract gives for it. |
| `contract-critical-drift` | The shape of the data differs from the contract: a value is in a different unit, a field has a different type, or a required or critical field is missing.  Drift takes precedence over a violation because a value in the wrong unit can not be compared with a limit. |
| `contract-not-found` | No contract was found for the asset. |
| `contract-not-measured` | There is a contract, but nothing is known about the asset that it can be checked against.  Survey the asset first. |

Units are compared exactly and are not converted.  Each finding is written to the audit log, and the `contractName`, `contractResult` and `contractFindings` request parameters are passed to the steps that follow.

The pack also has the `Egeria::EnforceDataContractProcess` [governance action process](/concepts/governance-action-process), which keeps an asset that breaks its contract away from its consumers until a steward has dealt with it.  Start it with the asset as the `newAsset` action target and the unique identifier of the steward in the `stewardGUID` request parameter.  Its steps run in the *Stewardship*, *AssetOnboarding* and *EgeriaWatchdog* engines from the Core Content Pack, so the [engine host](/concepts/engine-host) needs to be running all three.

1. `get-element-type` checks that the action target is an asset.
2. `evaluate-data-contract` checks the asset against its contract.  If it passes, the process ends.
3. `set-zone-membership` moves an asset with a violation or drift into the `quarantine` [governance zone](/concepts/governance-zone) and remembers the zones that it was in.  Use the `quarantineZones` request parameter to choose different zones.
4. `inform-steward` creates a [to do](/concepts/to-do) for the steward from the `Egeria::DataContractFailureToDoTemplate` template.  It names the contract and lists the findings.
5. `wait-for-steward` waits until the to do is completed.
6. `evaluate-data-contract` checks the asset again.  If it still fails, the process returns to step 4.
7. `set-zone-membership` returns the asset to the zones that it came from.
8. `record-decision` records the release as a [*Decision*](/types/0/0018-Decisions).  The asset is the outcome of the decision.  The contract and the steward's to do are the evidence that was assessed, with the steward as the assessor.

!!! attention "Define the quarantine zone before using it"
    A zone that has no governance zone access control in the user directory of the metadata access store's security connector locks everyone out of the elements in it.  The `quarantine` zone is defined in the `coco-user-directory` and `egeria-user-directory` supplied with Egeria; it is visible to the metadata architects and to the governance engines and integration connectors.  If you use a different zone, or your own user directory, define the zone first and make sure that the governance engine's user is able to read and update the elements in it.

!!! info "Regulated electronic signatures"
    Where the release needs a regulated electronic signature, the signature is made and kept in the validated system.  The `signatureRecordReference` request parameter of `record-decision` records where to find that signature record in the additional properties of the decision.  The decision refers to the signature; it is not the signature.

## Solution blueprint

The solution blueprint for the content pack, taken from Egeria's quickstart, shows how the connectors pass documents to one another.

--8<-- "snippets/blueprints/content-packs/bitol-content-pack-solution-blueprint-mermaid-graph.md"

!!! summary "Usage"
    Load this content pack into a [metadata access store](/concepts/metadata-access-store) with the [Runtime Manager](/services/omvs/runtime-manager/overview), or add it to the server's start-up archives.  Then add the *BitolIntegrationGroup* to an integration daemon.  Drop ODCS and ODPS documents into `loading-bay/bitol` to have them catalogued, and pick up the generated documents from `distribution-hub/bitol`.

    The mapping between the documents and open metadata is described in the [digital product management](/features/digital-product-management/overview) feature, and in the [connectors' README :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/integration-connectors/bitol-integration-connectors/README.md){ target=gh }.

--8<-- "snippets/abbr.md"
