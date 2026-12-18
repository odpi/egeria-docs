<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0583 Folder Layout Semantics

Model 0583 describes the specification of a standard layout for the files and directories beneath a directory (folder).  The specification says which names are allowed, which are required, and what the variable parts of a name mean.  It is typically organized in a [data dictionary](/types/5/0580-Data-Dictionaries).

The specification is separate from the [directory schema](/types/5/0538-Directory-Schemas) that records the path names found in a particular folder.  One specification may be matched by many folders.

![UML](0583-Folder-Layout-Semantics.svg)

## DataFolderLayoutSpecification entity

The *DataFolderLayoutSpecification* entity is an [*AuthoredReferenceable*](/types/0/0010-Base-Model) that describes a standard layout for a [data folder](/types/2/0220-Files-and-Folders).  It stands for the top-level folder of the layout.  Its *versionIdentifier* and *contentStatus* record the version of the specification and whether it is proposed, confirmed or retired.  More than one version of a specification can be in use at one time, each governing different folders.  Each version is a separate *DataFolderLayoutSpecification*, so the *versionIdentifier* is part of its *qualifiedName*, for example `DataFolderLayoutSpecification::simulation-campaign::2.1`.

* *appliesTo* - The kinds of folder that the specification is written for, for example `code-repo` or `docs-site`.  If it is not set, the specification applies to any folder.

## PathSegmentSpecification entity

The *PathSegmentSpecification* entity is an [*AuthoredReferenceable*](/types/0/0010-Base-Model) that describes the name of one kind of file or directory in the layout.  It does not say where in the layout the file or directory belongs, or whether it is required.  That is the job of the *AllowedPathSegment*, *RequiredPathSegment* and *UncheckedPathSegment* relationships, so the same segment can be used in more than one place.

A path segment belongs to one version of a specification.  It has the same *versionIdentifier* as the specification, and the *versionIdentifier* is part of its *qualifiedName*, so the path segments of two versions of a specification are separate elements.  For example, `DataFolderLayoutSpecification::simulation-campaign::2.1::dp={n}_pressure={p}/`.

* *segmentType* - Is this segment a `directory` or a `file`?
* *namePattern* - The pattern that the name of the file or directory must match.  It is literal text with optional tokens.  `{name}` is a token that matches any text, unless the segment has a *PathSegmentToken* relationship for it; `{name:regex}` matches the regular expression.  For example, `dp={n}_pressure={p}`.
* *tokenSeparator* - The text that separates the tokens in the name, for example `_`.  When it is set, the name is made up of the tokens of the path segment rather than described by the *namePattern* - see [Names made up of a list of tokens](#names-made-up-of-a-list-of-tokens).
* *keySeparator* - The text that separates the key of a token from its value, for example `-`.
* *artifactRole* - The role of the file or directory, for example `solver log`.
* *category* - The kind of thing that a matching file or directory is, for example `table`, `partition` or `subject`.

## PathGrammar relationship

The *PathGrammar* relationship links a *DataFolderLayoutSpecification* to each *PathSegmentSpecification* that it declares.

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.

## AllowedPathSegment relationship

The *AllowedPathSegment* relationship says that a file or directory matching the *PathSegmentSpecification* at end 2 is allowed directly inside the folder at end 1.  End 1 is either a directory *PathSegmentSpecification* or, for the top-level folder, the *DataFolderLayoutSpecification*.

The allowed segments of a folder are a closed set: anything in the folder that matches none of them (and none of its *UncheckedPathSegment* segments) is unexpected.  A folder with no *AllowedPathSegment* relationships is open, and nothing inside it is checked.

* *label* - The identifier of the rule in the specification, for example `AO-table`.
* *description* - Why the rule is made.
* *multiple* - May more than one file or directory in the folder match the segment?  If it is not set, more than one may match.
* *basis* - What the rule is based on, for example `convention` or `judgement`.
* *confidence* - Level of confidence in the rule. 0=unknown; 1=low confidence; 100=total confidence.

## RequiredPathSegment relationship

The *RequiredPathSegment* relationship says that at least one file or directory matching the *PathSegmentSpecification* at end 2 must be present directly inside the folder at end 1.  End 1 is either a directory *PathSegmentSpecification* or, for the top-level folder, the *DataFolderLayoutSpecification*.

* *label* - The identifier of the rule in the specification, for example `RQ-readme`.
* *description* - Why the rule is made.
* *forEachTokens* - The names of the tokens that the requirement is repeated for.  Every value seen for these tokens anywhere in the folder tree must have a matching file or directory in each folder at end 1.  For example, every subject must have every session.
* *whenPresent* - The requirement applies only to a folder that contains a file or directory of this name.
* *whenAbsent* - The requirement applies only to a folder that contains no file or directory matching any of these names.  The names may include `*` and `?`.
* *category* - The kind of requirement, for example `standard` for one that the standard makes and `study-consistency` for one that a particular use of the standard makes.
* *basis* - What the rule is based on, for example `convention` or `judgement`.
* *confidence* - Level of confidence in the rule. 0=unknown; 1=low confidence; 100=total confidence.

## UncheckedPathSegment relationship

The *UncheckedPathSegment* relationship says that a file or directory matching the *PathSegmentSpecification* at end 2 may be present directly inside the folder at end 1, and that it is not checked.  It is counted, but nothing inside it is looked at.  End 1 is either a directory *PathSegmentSpecification* or, for the top-level folder, the *DataFolderLayoutSpecification*.

* *label* - The identifier of the rule in the specification.
* *description* - Why the rule is made.
* *basis* - What the rule is based on, for example `convention` or `judgement`.
* *confidence* - Level of confidence in the rule. 0=unknown; 1=low confidence; 100=total confidence.

## PathSegmentToken relationship

The *PathSegmentToken* relationship links a *PathSegmentSpecification* to the [*DataField*](/types/5/0580-Data-Dictionaries) that describes one of the tokens in its *namePattern*.  The values that the token may take come from the [data class](/types/5/0541-Data-Classes-and-Data-Grains) linked to the data field with the [*DataValueDefinition*](/types/5/0540-Data-Value-Specifications) relationship: its *dataPatterns* are regular expressions and its *valueList* is a list of allowed values.

Two segments that are linked to the same data field with the same *tokenName* share the token.  A file or directory matches the second segment only if its value for the token is the same as the value in the path above it.

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.
* *tokenName* - The name of the token in the *namePattern*.
* *position* - The position of the token in the name, starting from 1.
* *recordValue* - Is the value of the token to be recorded as a [*DataValue*](/types/2/0208-Data-Values) for each matching file or directory that is catalogued?
* *tokenKey* - The literal text that introduces the value of the token in the name, for example `sub`.  A token with no key is written as its value alone.
* *optional* - May the token be left out of the name?  If it is not set, the token is needed.
* *whenTokenName* - The name of the token whose value decides whether this description of the token applies.
* *whenValues* - This description of the token applies only when the token named in *whenTokenName* has one of these values.
* *requiredWhenTokenName* - The name of the token whose value decides whether this optional token is required.
* *requiredWhenValues* - This optional token is required when the token named in *requiredWhenTokenName* has one of these values.

The last six attributes are used when the path segment has a *tokenSeparator*.

### Names made up of a list of tokens

Some standards describe a file name as an ordered list of labelled values rather than fixed text with gaps.  For example, a [BIDS](https://bids-specification.readthedocs.io/) scan is named `sub-<label>[_ses-<label>][_task-<label>][_run-<index>]_<suffix><extension>`, as in `sub-01_ses-02_task-rest_bold.nii.gz`.

A *PathSegmentSpecification* with a *tokenSeparator* describes such a name.  Its name is made up of its tokens, in the order of their *position*, with the *tokenSeparator* between them.  The *namePattern* is then only a description that is shown to people.

* A token with a *tokenKey* is written as its key, the *keySeparator* of the path segment, and its value: `sub-01`.
* A token with no *tokenKey* is written as its value alone: `bold`.
* A token with no *tokenKey* whose values all begin with a dot is a file extension.  It is written directly after the token before it, with no separator: `bold.nii.gz`.
* The values that a token may take come from the data class of its data field.  A token whose data field has no data class takes any text up to the next separator.
* A token must be present unless it is *optional*.  An optional token is required when the token named in *requiredWhenTokenName* has one of the *requiredWhenValues* - a `task` is needed when the suffix is `bold`, for example.
* A token may have several *PathSegmentToken* relationships with the same *tokenName* and *position*, each to a different data field.  Each applies when the token named in *whenTokenName* has one of the *whenValues*, so the suffixes allowed in an `anat` directory can differ from those allowed in a `func` directory, and the extensions can depend on the suffix.  A relationship with no *whenTokenName* applies when none of the others do.  The token named in *whenTokenName* may be in the same name or in the name of one of the directories above.

## PathSegmentContent relationship

The *PathSegmentContent* relationship links a *PathSegmentSpecification* for a file to a [*DataStructure*](/types/5/0580-Data-Dictionaries) that describes the fields that the content of a matching file must have.  Each field is a [*DataField*](/types/5/0580-Data-Dictionaries) that is a member of the data structure:

* The *displayName* of the data field is the name of the field in the file.
* The field must be present, with a value, if the *isNullable* attribute of the data field is false or its *minimumLength* is greater than zero.
* The value of the field must match one of the *dataPatterns*, or be one of the values in the *valueList*, of the [data class](/types/5/0541-Data-Classes-and-Data-Grains) linked to the data field with *DataValueDefinition*.

The same data structure can be linked to the schema of the catalogued file, so that what the layout expects and what the file has are described in one place.

* *label* - The identifier of the rule in the specification, for example `CT-description`.
* *description* - Why the rule is made.

## DataFolderLayoutExtension relationship

The *DataFolderLayoutExtension* relationship is used to link two *DataFolderLayoutSpecification* entities to show that one extends the other.  The rules in the extension are added to the rules in the base.

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.

## DataFolderLayoutDefinition relationship

The *DataFolderLayoutDefinition* relationship is used to link a [*GovernanceDefinition*](/types/4/0401-Governance-Definitions), such as a [*LayoutStandardRule*](/types/4/0438-Naming-Standards) or a [*CertificationType*](/types/4/0482-Certifications), to the *DataFolderLayoutSpecification* that the governance definition requires.  The layout is shared by every data folder linked to the governance definition with [*GovernedBy*](/types/4/0401-Governance-Definitions).

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.

## DirectorySchemaTypeDefinition relationship

The *DirectorySchemaTypeDefinition* relationship is used to link a *DataFolderLayoutSpecification* to a [*DirectorySchemaType*](/types/5/0538-Directory-Schemas) to show that the path names described by the schema type were matched against the specification.

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.

## PathSegmentDefinition relationship

The *PathSegmentDefinition* relationship is used to link a *PathSegmentSpecification* to a [*PathSegmentAttribute*](/types/5/0538-Directory-Schemas) to show that the files or directories described by the path segment attribute match the specification.  A path segment attribute with no *PathSegmentDefinition* describes files or directories that match nothing in the specification.

* *label* - label for the relationship - used in diagrams and summaries.
* *description* - Description of the relationship in free-text.

--8<-- "snippets/abbr.md"
