<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0538 Directory Schemas

Model 0538 describes the path names of the files and directories found beneath a directory (folder).  It is a schema for a directory tree, in the same way that a relational schema describes the tables and columns of a database.  The rules that the path names should follow are described separately, in a [folder layout specification](/types/5/0583-Folder-Layout-Semantics).

![UML](0538-Directory-Schemas.svg)

## DirectorySchemaType entity

The *DirectorySchemaType* entity is a [*RootSchemaType*](/types/5/0530-Tabular-Schemas) that describes the root of a directory (folder) layout.  It is linked to the top-level *PathSegmentAttribute* entities with the [*AttributeForSchema*](/types/5/0505-Schema-Attributes) relationship.

A *DirectorySchemaType* is attached to the [*DataFolder*](/types/2/0220-Files-and-Folders) that it describes with the [*Schema*](/types/5/0503-Asset-Schema) relationship.  It belongs to that folder.  If the path names were matched against a [*DataFolderLayoutSpecification*](/types/5/0583-Folder-Layout-Semantics), the schema type is linked to the specification with the [*DirectorySchemaTypeDefinition*](/types/5/0583-Folder-Layout-Semantics) relationship.

## PathSegmentAttribute entity

The *PathSegmentAttribute* entity describes the files or directories of one kind found at one place in the directory tree.  There is one for each distinct name or name pattern, not one for each file.  It inherits from [*SchemaAttribute*](/types/5/0505-Schema-Attributes).  A segment that sits inside a directory segment is linked to it with the [*NestedSchemaAttribute*](/types/5/0505-Schema-Attributes) relationship.  The *position* attribute of the linking relationship orders the segments.

* *segmentType* - Is this segment a `directory` or a `file`?
* *namePattern* - The name of the file or directory, or the pattern that describes the names of all of the matching files or directories.  A pattern is literal text with variables: `{name}` matches any text and `{name:regex}` matches the regular expression.  For example, `dp={n}_pressure={p}`.
* *multiple* - Does more than one file or directory match this segment?
* *artifactRole* - The role of the file or directory, for example `solver log`.

A segment that matches part of a folder layout specification is linked to the [*PathSegmentSpecification*](/types/5/0583-Folder-Layout-Semantics) with the [*PathSegmentDefinition*](/types/5/0583-Folder-Layout-Semantics) relationship.  A segment with no such link describes files or directories that the specification does not expect.

The catalogued files, folders and compound assets whose path names match the segment are linked to it with the [*LineageMapping*](/types/7/0770-Lineage-Mapping) relationship.  The catalogued element is the source element and the *PathSegmentAttribute* is the target element.

The depth of a segment comes from its nesting, and a segment is variable if its *namePattern* includes a variable.  Neither is stored.

--8<-- "snippets/abbr.md"
