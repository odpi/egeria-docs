<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0690 Request for Action

A [Request For Action (RfA)](/concepts/request-for-action) identifies an issue detected by a [Survey Action Service](/concepts/survey-action-service) while it is running.

![UML](0690-Request-For-Action.svg)

## RequestForAction entity

The *RequestForAction* entity is a type of [DataFieldAnnotation](/types/6/0610-Annotations) that requests some form of follow on action.  This action may be an automated [governance action](/concepts/governance-action) or, more typically, requires a steward to resolve.  It is not the responsibility of the Survey Action Service to find the means to resolve the issue - it is only responsible for reporting it.

* *actionSourceName* - Name of the activity that revealed the need for action.
* *actionRequested* - What needs to be done.
* *actionProperties* - Additional information for use during action processing.
 

## PathViolationAnnotation entity

The *PathViolationAnnotation* entity is a *RequestForAction* that reports one file or directory that breaks the layout standard of a surveyed directory.  It is created when the layout standard is enforced (see [*LayoutStandardRule*](/types/4/0438-Naming-Standards)).

The *annotationType* says what kind of violation it is (for example, `Missing Required Path` or `Unexpected File` when it is created by the Folder Survey Service), and the *annotationSubject* is the canonical path name of the offending file or directory.

* *ruleViolated* - The unique name of the rule (or, if there is no rule, of the layout) that is broken.
* *offendingPath* - The path name of the file or directory that is missing, unexpected or badly named.
* *expectedPattern* - The name pattern, or patterns, expected at this point in the directory tree.

## RequestForActionTarget relationship

The *RequestForActionTarget* relationship identifies the [Referenceable](/types/0/0010-Base-Model) entity that needs work.  It may be the asset being surveyed, or a different element.

* *actionTargetName* - The name to identify the action target to the actor that processes it.

--8<-- "snippets/abbr.md"