<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0538 Directory Schemas

Model 0538 describes the expected layout of the files and directories beneath a directory (folder).  The layout is a schema for a directory tree, in the same way that a relational schema describes the tables and columns of a database.  It is used to check that a directory follows its layout standard and to record the layout that a survey proposes for a directory that has none.

![UML](0538-Directory-Schemas.svg)

## DirectorySchemaType entity

The *DirectorySchemaType* entity is a [*RootSchemaType*](/types/5/0530-Tabular-Schemas) that describes the root of a directory layout.  It inherits from [*RootSchemaType*](/types/5/0530-Tabular-Schemas/#rootschematype-entity) and is linked to the top-level *PathSegmentAttribute* entities with the [*AttributeForSchema*](/types/5/0505-Schema-Attributes) relationship.

A *DirectorySchemaType* is attached in one of two ways:

* To the [*FileFolder*](/types/2/0220-Files-and-Folders) that it describes, with the [*Schema*](/types/5/0503-Asset-Schema) relationship.  The layout belongs to that folder.
* To a [*LayoutStandardRule*](/types/4/0438-Naming-Standards) with the [*ImplementedBy*](/types/7/0737-Solution-Implementation) relationship.  The layout is then shared by every folder that is linked to the rule with [*GovernedBy*](/types/4/0401-Governance-Definitions).

A layout attached directly to a folder takes precedence over a layout that is shared through a rule.

## PathSegmentAttribute entity

The *PathSegmentAttribute* entity describes one file or directory in the layout.  It inherits from [*SchemaAttribute*](/types/5/0505-Schema-Attributes).  A segment that sits inside a directory segment is linked to it with the [*NestedSchemaAttribute*](/types/5/0505-Schema-Attributes) relationship.  The *position* attribute of the linking relationship orders the segments.

* *segmentType* - Is this segment a `directory` or a `file`?
* *namePattern* - The pattern that the name of the file or directory must match.  It is literal text with optional variables.  `{name}` matches any text; `{name:regex}` matches the regular expression.  For example, `dp={n:\d{3}}_pressure={p}`.
* *required* - Must at least one file or directory match this segment?
* *multiple* - May more than one file or directory match this segment?
* *artifactRole* - The role of the file or directory, for example `solver log`.

The depth of a segment comes from its nesting, and a segment is variable if its *namePattern* includes a variable.  Neither is stored.

--8<-- "snippets/abbr.md"
