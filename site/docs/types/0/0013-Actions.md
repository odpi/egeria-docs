<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# 0013 Actions

Actions are [processes](/types/0/0010-Base-Model) triggered by events.  They may be performed by a person, team or automated process.

![UML](0013-Actions.svg "Describing an action")

## Action entity

The *Action* entity provides a common base class for the [ToDo](/types/1/0135-Actions-For-People), [Meeting](/types/1/0135-Actions-For-People), [Review](/types/1/0135-Actions-For-People), [Notification](/types/1/0135-Actions-For-People), and the [EngineAction](/types/4/0463-Engine-Actions) entities.  It indicates an action that either needs to be taken, is in progress, or has been taken.

* *situation* - The activity/discovery of the producer that resulted in this action.

## ActionRequester relationship

The *ActionRequester* links the source for the action, such as a person, meeting or a governance action, to the *Action* entity.

* *label* - type of request.
* *description* - description of the request.
* *iscQualifiedName* - qualified name of the associated information supply chain.
* *derivation* - where did the lineage relationship come from?
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).

## Actions relationship

The *Actions* relationship links the *Action* entity to the reason or cause of the necessary action.  This is so we can distinguish between the creator (source) of the *Action* and the element (specific rule, project, incident report, deliverable, situation or plan of action) that is being supported/resolved by the action. 

## ActionTarget relationship

The *ActionTarget* relationship associates an *Action* entity with one or more elements to work on. The attributes are:

* *actionTargetName* - The name to identify the action target to the actor that processes it.
* *connectionName* - Optional name of the connection to use if the action target is an asset with more than one connection.  It is matched to the *connectionName* in the asset's [*ResourceConnection*](/types/2/0205-Connection-Linkage) relationships.  A governance service can be asked to use a different connection with the `connectionName` [request parameter](/guides/developer/using-connectors/#connecting-to-assets-with-different-levels-of-security).
* *activityStatus* - The status of the work on this element.
* *startTime* - Date/time that work started on this element.
* *completionTime* - Date/time that work stopped on this element.
* *completionMessage* - Message to provide additional information on the results of acting on the target by the actor or the reasons for any failures.

???+ info "Further information"
    Actions are managed using the [Asset Maker API](../../services/omvs/asset-maker/overview.md).

--8<-- "snippets/abbr.md"
