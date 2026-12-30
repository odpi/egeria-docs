
<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

# Leveraging your files

Files are everywhere in an organization's data landscape - extracts, exports, configuration, logs, source code, documents, images and more, spread across file systems, shared drives and cloud storage.  Unlike a database, a file system has no catalog of its own: a directory listing gives you names and sizes, but nothing about what a file actually contains or why it matters.

Egeria's *file connectors* close that gap.  They can:

* **Survey** a file, or a folder (and everything nested underneath it), to build a picture of what is there - counts and sizes of files, and increasingly, *what kind* of files they are - and capture that picture as a survey report.
* **Classify** each file against Egeria's file reference data, matching its name or extension to a file type, and from there to the kind of open metadata asset and technology it represents.  This is what turns "a file called `readme.md`" into "a `README File` - a `Document`, encoded in Markdown".
* **Catalog** files and folders as open metadata assets, keeping them synchronized as files are added, changed or removed.

Because Egeria already knows what several hundred common file names and extensions mean, it can tell you a great deal about a folder full of unfamiliar files before anyone opens a single one of them.


## Understanding file content through Egeria's file reference data

A file's name or extension is usually the best clue available to what it contains - `.csv` files hold tabular data, `pom.xml` is a Maven build file, `README.md` documents the directory it sits in.  Egeria packages this knowledge as [*file type*](/concepts/file-type) reference data: several hundred entries mapping a file name or extension to:

* A **file type** - a human-readable classification such as *CSV File*, *README File* or *Personal Information Exchange File* - together with its **encoding** (for example `CSV`, `XML`, `JSON`, `PDF`) where that is known.
* An **asset sub-type name** - the more specific open metadata type the file should be catalogued as, such as `CSVFile`, `Document`, `PropertiesFile`, `SpreadsheetFile` or `KeystoreFile`.
* A **deployed implementation type** - the broader category of technology the file represents, such as *Data File*, *Program File*, *Archive File* or *Log File*.

The reference data is looked up in two steps: first by exact **file name** (so special files like `pom.xml`, `Dockerfile`, `LICENSE` or `.gitignore` are recognized regardless of any extension), and only if that doesn't match, by **file extension**.  A handful of examples from the full table:

| File name / extension | File Type                            | Encoding | Deployed Implementation Type |
|------------------------|---------------------------------------|----------|-------------------------------|
| `pom.xml`              | Apache Maven Build File               | XML      | Program File                  |
| `README.md`            | README File                           | Markdown | Data File                     |
| `.csv`                 | CSV File                              | CSV      | Data File                     |
| `.pdf`                 | Portable Document Format (PDF) File   | PDF      | Data File                     |
| `.p12` / `.pfx`        | Personal Information Exchange File    | PKCS#12  | Data File                     |
| `.parquet`             | Parquet File                          | Parquet  | Data File                     |
| `.py`                  | Python Program File                   |          | Program File                  |

See [File Type](/concepts/file-type) for the complete list, covering documents, spreadsheets, images, audio, video, source code, scripts, archives, keystores, logs and Egeria's own configuration and archive files.  Because this reference data lives in the open metadata ecosystem itself (not hard-coded into a connector), it can be extended - if your organization has its own special file names or extensions that carry meaning, they can be added as further valid values.


### How the survey and cataloguing connectors use it

This reference data isn't just for browsing - it is applied automatically wherever Egeria looks at a file:

* When the **File Survey Service** examines a single file, it uses the file reference data (via the *FileClassifier*) to produce an *Extract File Properties* annotation.  Alongside the physical attributes visible through the file system (size, timestamps, read/write/execute permissions, whether it's a symbolic link or hidden), this annotation records the file's classified **File Type**, **Deployed Implementation Type** and **Asset Type Name**.
* When the **Folder Survey Service** examines a folder, it classifies every file it finds and rolls the results up into a set of profile annotations - so instead of reading through hundreds of file names yourself, you get a breakdown of what's actually in the folder:

    * *Profile File Extensions* - a count of occurrences of each file extension found.
    * *Profile File Types* - the same files, grouped by their classified file type.
    * *Profile Asset Types* - grouped by the open metadata asset type they would be catalogued as.
    * *Profile Deployed Implementation Types* - grouped by the broader technology category (Data File, Program File, Archive File, and so on).
    * *Missing File Reference Data* - a list of the files that **couldn't** be classified.  This doubles as a to-do list: if any of them turn out to be significant, the reference data can be extended to recognize them next time.

  These, together with basic counts (*Capture File Counts* - total files, subdirectories, readable/writable/executable/hidden/symbolic-link counts) are recorded as [annotations](/frameworks/osf/overview) on the survey report for the folder.
* The **Data Files Monitor** and **Data Folder Monitor** integration connectors use the same classification when they catalogue files: the file type, encoding, asset type and deployed implementation type it resolves to become properties of the resulting `DataFile` or `DataFolder` asset, so the classification is preserved in open metadata, not just in the survey report.

??? example "Example annotations from surveying a folder"
    ```json
    {
      "class": "ResourcePhysicalStatusAnnotation",
      "annotationType": "Extract File Properties",
      "summary": "Extract properties from the file.",
      "explanation": "Extract the properties that visible through the standard File interface and classify the file using reference data.",
      "analysisStep": "Measure Resource",
      "size": 4021,
      "resourceProperties": {
        "File Name": "README.md",
        "File Extension": "md",
        "Open metadata type name for asset": "Document",
        "File Type": "README File",
        "Deployed Implementation Type": "Data File",
        "Readable file?": "true",
        "Writeable file?": "true",
        "Executable file?": "false",
        "Hidden file?": "false"
      }
    }
    ```
    ```json
    {
      "class": "ResourceProfileAnnotation",
      "annotationType": "Profile Deployed Implementation Types",
      "summary": "Iterate through files under a directory (folder) and count each potential deployed implementation type if they were to be catalogued in open metadata.",
      "explanation": "The deployed implementation type reflects the technology employed within this resource.  The deployed implementation type is defined as reference data in Egeria.",
      "analysisStep": "Profiling Associated Resources",
      "valueCount": {
        "Data File": 128,
        "Program File": 34,
        "Archive File": 6,
        "Log File": 2
      }
    }
    ```

<!-- SCREENSHOT PLACEHOLDER: file-survey-report-annotations.png - the classification-based annotations produced by a Folder survey, as shown against the asset in the Egeria UI. -->
*(Screenshot to follow: the survey report and its file-classification annotations, as displayed against the surveyed folder in the Egeria UI.)*


## File Surveys

The file survey connectors contain the implementation of four [survey action services](/concepts/survey-action-service) that extract and report on files and folders.  The connectors are provided by the Egeria community.

* **Folder Survey Service** - analyses the files nested in a folder.  The depth of the survey is controlled by the `analysisLevel` request parameter:

    * `TOP_LEVEL_ONLY` (the default) produces summary statistics for the top-level directory only.
    * `ALL_FOLDERS` produces statistics for the top-level directory and all subdirectories.
    * `TOP_LEVEL_AND_FILES` produces statistics for the top-level directory and classifies all the files found directly within it.
    * `ALL_FOLDERS_AND_FILES` produces statistics for all directories and classifies all files, at every level.

    It also checks the folder against each of its layout standards, and each catalogued folder nested beneath it against that folder's own layout standards.  See [Keeping directories to a standard layout](#keeping-directories-to-a-standard-layout).

    It reports a set of files that form a single data set as one compound asset, and it does not profile again a directory that has not changed since an earlier survey.  See [Treating many files as one data set](#treating-many-files-as-one-data-set) and [Surveying only what has changed](#surveying-only-what-has-changed).

    It reads the manifest and header files inside each compound asset.  See [Reading what a file says about itself](#reading-what-a-file-says-about-itself).

* **File Survey Service** - extracts properties about a single file and classifies it using Egeria's file reference data, as described above.  If the file is a manifest, or is in a scientific format that describes itself, it also reports what the file says.  See [Reading what a file says about itself](#reading-what-a-file-says-about-itself).

* **CSV Survey Service** - analyses the internals of a CSV file to determine the schema (column structure) and to profile the data in each column.

* **Parquet Survey Service** - analyses the footer of an Apache Parquet file to determine the schema and to profile the data in each column.  See [Working with Apache Parquet files](#working-with-apache-parquet-files).


## Working with Apache Parquet files

[Apache Parquet](https://parquet.apache.org/) is a column-oriented file format that is widely used to store data for analytics.  A Parquet file describes itself: it ends with a *footer* where the software that wrote the file records the schema of the data, how the rows are divided into *row groups*, how the values are compressed and encoded, and statistics about the values in each column.

Egeria uses the footer to describe a Parquet file without reading the data in it.  This means that:

* describing a file takes the same time whatever its size;
* the description is available for files written to any version of the Parquet format, using any encoding and any compression algorithm; and
* no Parquet, Hadoop or compression libraries are needed.

### Cataloguing Parquet files

A file with a file extension of `.parquet` is recognized by the file reference data as a *Parquet File*.  The connectors that catalogue files create a [*ParquetFile*](/types/2/0220-Files-and-Folders/#parquetfile-entity) asset for it, with a deployed implementation type of *Parquet Data File*.  The asset is created from the *Parquet Data File* template in the [Core Content Pack](/content-packs/core-content-pack/overview), which gives it a connection to the Parquet File Store connector.

### Surveying Parquet files

The `survey-parquet-file` survey is the survey listed for the *Parquet Data File* technology type.  It has four analysis steps, and the `finalAnalysisStep` request parameter can be used to stop the survey early.

| Analysis step | Annotation | What is recorded |
|:--------------|:-----------|:-----------------|
| Check Asset | | Checks that the asset is a *ParquetFile* with a connection to the Parquet File Store connector. |
| Measure Resource | *Extract File Properties* | The properties of the file that are visible through the file system.  This is the annotation that the File Survey Service produces. |
| Measure Resource | *Extract Parquet File Properties* | The number of rows, row groups and columns; the compressed and uncompressed size of the data; the software that wrote the file; and the features of the Parquet format that the file uses.  These show what a reader needs to support in order to read the file. |
| Schema Extraction | *Extract Schema From Footer* | The number of columns and their names.  A *TabularColumn* is attached to the asset's schema type for each top-level column, with its name, position, data type and whether it is nullable.  If the asset already has a schema, matching columns are updated, new columns are added, and columns that are no longer in the file are archived. |
| Profile Data | *Profile Column From Statistics* | For each column that holds values: the smallest and largest values; the number of values, nulls and distinct values; its compressed and uncompressed size; and how the values are stored. |

The last step also counts how many times each value occurs in a top-level column, provided the column has no more than 100 different values.  This is intended for columns that hold codes or categories.  It is the only part of the survey that reads the data in the file.

!!! info "What to expect from the column profiles"
    * The smallest, largest and distinct values come from the statistics that the writer of the file chose to save.  They are left out if the writer did not save them, or saved them in a form that is known to be unreliable.
    * A column that contains nested data (an array, map or structure) is catalogued as one column, with a data type that describes its structure.  It has a profile for each of the nested columns that hold values.
    * Counting the values needs the DuckDB JDBC driver, which is included in the OMAG Server Platform.  Without it, the survey completes without the counts and logs message `SURVEY-ACTION-SERVICE-0007`.
    * Columns that are encrypted are identified, and have no statistics.  A file with an encrypted footer can not be described.

### Reading the data in Parquet files

The Parquet connectors read the rows in a file through the [DuckDB](https://duckdb.org/) JDBC driver, which has a complete implementation of the Parquet format.  The driver is included in the OMAG Server Platform.  In a runtime without the driver, the connectors still describe the file, but a request to read a row fails with the `PARQUET-FILE-CONNECTOR-400-005` exception.  The connectors do not write to Parquet files.

A Parquet file can also be catalogued as a [tabular data set](/concepts/tabular-data-set) rather than as a file.  This is for consumers that are interested in the table of data, and not in how it is stored.  The Core Content Pack has a template for each of these deployed implementation types:

* *Parquet Tabular Data Set* - a single Parquet file.  The `directoryPathName` and `tableName` configuration properties identify the file, which is called `<tableName>.parquet`.  The optional `tableDescription` configuration property describes the table.
* *Parquet Tabular Data Set Collection* - a directory of Parquet files, identified by the `directoryPathName` configuration property.  Each file in the directory is a table, named after the file.

These are the same configuration properties as are used by the equivalent connectors for CSV files.

### Parquet files in data sharing hubs

The [Liskov Data Sharing Hub Manager](/patterns/harvest-and-publish/overview/#the-liskov-data-sharing-hub-manager) keeps Parquet files catalogued and surveyed, and adds their columns to the data dictionary of a [data sharing hub](/concepts/data-sharing-hub).  This applies to a Parquet file that is a member of the hub, and to the Parquet files catalogued from a directory that is a member.  The files in a directory are matched to it using their path names - see [File System Normalization](/features/file-system-normalization/overview).


## Treating many files as one data set

Some data sets are stored as many files.  An OpenFOAM simulation case is a directory with `constant`, `system` and time directories.  A Zarr store is a directory with a file for each chunk of each array.  An XDMF file is of no use without the HDF5 file beside it.  Catalogued file by file, one of these becomes hundreds of `DataFile` assets that mean nothing on their own.

A *compound asset* is a directory, or a group of files in the same directory, that is treated as a single data set.  Egeria recognizes compound assets with *compound asset rules*.  The survey and cataloguing connectors share the rules, so they agree on what is a compound asset.

* The **Folder Survey Service** reports each compound asset in one *Compound Asset* annotation.  It names the rule, records what the rule found (the *fold evidence*), and gives the number of files and directories inside the compound asset, their total size and the time of the latest change.  The survey does not go any further into the compound asset, so its files are not classified or profiled individually.  They are included in the totals for the surveyed folder, which also gives the number of compound assets and the number of files inside them.
* The **Data Files Monitor Integration Connector** catalogues each compound asset as one [`DataFileCollection`](/types/2/0220-Files-and-Folders).  The files inside it are not catalogued.  The data set's `resourceName` is the path name of the compound asset, its `deployedImplementationType` comes from the rule, and its `additionalProperties` record the rule, the fold evidence and the counts.  It is given the governance zones of the folder above it, in the same way as a file, and is linked to that folder with a *DataSetContent* relationship.  When the files inside it change, the counts are updated.  When it is removed from the file system, the data set is archived or deleted.

When one compound asset is inside another, the outer one is used.  For example, a Zarr store in the `postProcessing` directory of an OpenFOAM case is part of the case.  The surveyed, or monitored, directory itself is never treated as a compound asset.

### Compound asset rules

There are five types of rule.

| Rule type | Recognizes | Conditions |
|---|---|---|
| `directorySignature` | A directory that holds particular directories. | `requiredDirectories`, `anyOfDirectories` |
| `marker` | A directory that holds a marker file. | `requiredFiles`, `anyOfFiles` |
| `suffix` | A directory whose name follows a pattern. | `directoryNamePattern` |
| `manifest` | A directory that holds a manifest file describing the files packaged with it. | `requiredFiles`, `anyOfFiles` |
| `siblingPairing` | A file and the files of the same name, with other file extensions, beside it. | `primaryExtension`, `companionExtensions` |

Any rule for a directory may combine `directoryNamePattern`, `requiredDirectories`, `anyOfDirectories`, `requiredFiles` and `anyOfFiles`.  Each is a comma-separated list of patterns, where `*` matches any characters, `?` matches one character and `[0-9]` matches one of a range of characters.  Every pattern in a `required...` condition, and at least one pattern in an `anyOf...` condition, must match the name of a file or directory directly inside the directory.  A rule may also give the `deployedImplementationType` for the data set.

The [Files Content Pack](/content-packs/files-content-pack/overview) supplies a starter set of rules:

| Rule | Type | Recognizes |
|---|---|---|
| `openfoam-case` | `directorySignature` | A directory with `constant` and `system` directories and at least one time directory, such as `0`. |
| `zarr-v3-store` | `marker` | A directory with a `zarr.json` file. |
| `zarr-v2-store` | `marker` | A directory with a `.zgroup`, `.zarray` or `.zmetadata` file. |
| `zarr-directory` | `suffix` | A directory whose name ends in `.zarr`. |
| `delta-lake-table` | `directorySignature` | A directory with a `_delta_log` directory. |
| `ro-crate` | `manifest` | A directory with a `ro-crate-metadata.json` file. |
| `frictionless-data-package` | `manifest` | A directory with a `datapackage.json` file. |
| `xdmf-hdf5-pair` | `siblingPairing` | A `.xdmf` file with a `.h5` or `.hdf5` file of the same name. |

The rules are stored in open metadata as [valid metadata values](/guides/planning/valid-values/overview) for the property name `compoundAssetRule`.  The preferred value is the name of the rule and the conditions are its additional properties.  To add a rule for everyone, add a valid metadata value.  The rules are used in name order, and the first rule that matches is used.

To add a rule for one survey, or one cataloguer, use `compoundAssetRules`.  This is a request parameter of the folder survey and a configuration property of the Data Files Monitor Integration Connector (for the connector or for one catalog target).  It holds one rule per line, or rules separated by `|`.  A rule with the same name as a stored rule replaces it.

```
mesh-case: ruleType=directorySignature; requiredDirectories=mesh,results; deployedImplementationType=Mesh Case
```

To turn folding off, set `compoundAssetFolding` to `NONE` in the same place.  Every file is then surveyed, or catalogued, individually.

## Surveying only what has changed

A survey of a large directory tree takes time, and most of the tree is usually the same as it was the last time.  The Folder Survey Service records a *change fingerprint* for the surveyed folder and for the directories beneath it, and uses the fingerprints from earlier surveys to skip the directories that have not changed.

* The change fingerprint of a directory is a hash of the names, sizes and last modified times of its files, and the names and fingerprints of its directories.  It is the same in two surveys only if nothing beneath the directory has been added, removed, renamed, resized or rewritten.
* Each fingerprint is recorded in a [*FingerprintAnnotation*](/types/6/0620-Resource-Profiling) with the annotation type *Change Fingerprint*.  The fingerprint is in `changeFingerprint` and the way it was calculated is in `changeFingerprintAlgorithm`.  The profile of the directory is kept with it.
* When a later survey finds a directory with the same change fingerprint, it takes the directory's profile from the earlier survey.  It does not classify or measure the files again.
* Two surveys of an unchanged folder report the same annotations.  The second survey reuses each annotation from the first, only its *measurementTime* changes, and its link to the second survey report is labelled `unchanged`.  The [Liskov Data Sharing Hub Manager](/patterns/harvest-and-publish/overview/#the-liskov-data-sharing-hub-manager) relies on this to survey a folder less often while it is not changing.
* The audit log message `SURVEY-ACTION-SERVICE-0019` gives, for each survey, the number of directories that were checked, the number that were unchanged and the number of files in them.

The files are not opened, so the fingerprint is quick to calculate.  It is a change detector and nothing more.  It is not a hash of the content of the files, and it is not evidence that a file has not been altered: a file that is rewritten with content of the same length, and has its last modified time put back, has the same change fingerprint.  A hash of the content of a file or data value belongs in its `fingerprint` property.

The survey is controlled by two request parameters:

* `changeDetection` is `SKIP_UNCHANGED` by default.  `FULL_RESCAN` profiles every directory again and records new fingerprints.  Use it after adding to the [file reference data](#understanding-file-content-through-egerias-file-reference-data), since the classification of a file is not part of the fingerprint.  `NONE` neither uses nor records fingerprints.
* `changeDetectionDepth` is the number of levels of directory, beneath the surveyed folder, that have their own fingerprint.  The default is 2.  A larger value lets the survey skip smaller parts of a tree that has changed, at the cost of more annotations.

Nothing is skipped when the `analysisLevel` asks for measurements of every folder or file, or for a directory whose profile was too large to keep with its fingerprint or included files that could not be read.  A profile is only used by a survey that folds compound assets with the same rules.

## Reading what a file says about itself

Many files carry a description of the data: a manifest that lists the files in a data set, or the header of a scientific file that names the arrays inside it.  The file surveys read these descriptions with *format extractors* and report them as annotations.  Nothing is added to the catalog apart from the annotations.

| Format | Files recognized | What is reported |
|---|---|---|
| RO-Crate | `ro-crate-metadata.json` | Name, description, license, author, publisher and keywords of the root data set; its parts; the number of entities of each type. |
| Frictionless Data Package | `datapackage.json` | Title, version and licenses; each resource; the fields of each table schema. |
| DVC | `dvc.yaml`, `dvc.lock`, `*.dvc` | Each stage with its command, dependencies, outputs, metrics and parameters. |
| Kedro Data Catalog | `catalog*.yml`, `catalog*.yaml` | Each data set with its type and location. |
| CDISC Define-XML | `define*.xml` | Study, standard, each data set and its variables. |
| Zarr | `.zgroup`, `.zarray`, `.zattrs`, `.zmetadata`, `zarr.json` | Format version, attributes, and each array with its data type, shape and compressor. |
| HDF5 | `.h5`, `.hdf5`, `.hdf`, `.he5`, `.nc`, `.nc4`, `.cgns`, `.med`, `.h5m` | Each group; each data set with its datatype and shape; the simple attributes. |
| XDMF | `.xdmf`, `.xmf` | Each grid with its topology, geometry and attributes; the data files it names. |
| STEP | `.step`, `.stp`, `.p21` | The file description, file name and schema from the header, and the application protocol (such as AP242) that the schema names. |
| OpenFOAM dictionary | `controlDict`, `fvSchemes`, `fvSolution`, `blockMeshDict`, `decomposeParDict` and the property files | The `FoamFile` header, the top-level settings and the settings in each sub-dictionary. |
| CalculiX input deck | `.inp` | Heading, the number of times each keyword is used, materials, element types, analysis procedures and included files. |
| KPI values | `kpis.json`, `kpi.json`, `*.kpis.json`, `*.kpi.json` | Each named value, with its unit if the file gives one. |

An extractor reads only the manifest or the header.  It never reads the data, and it stops when it has read its *byte budget* from a file.  It needs no extra libraries; the HDF5 extractor reads the structure of the file directly.

* The **File Survey Service** uses the extractor that fits the file it is surveying.  The description is in a [*ResourceMeasureAnnotation*](/types/6/0660-Resource-Measures) with the annotation type *Format Metadata*.  If the file declares fields, such as the columns of the tables in a data package or the data sets in an HDF5 file, they are listed in a [*SchemaAnalysisAnnotation*](/types/6/0615-Schema-Extraction) with the annotation type *Declared Schema*.
* The **Folder Survey Service** uses the extractors on each [compound asset](#treating-many-files-as-one-data-set) that it finds.  For a directory, it reads the files that an extractor recognizes in the directory and in the two levels of directory beneath it, up to 12 files.  For a group of sibling files, it reads the files in the group.  The annotation types are *Compound Asset Format Metadata* and *Compound Asset Declared Schema*.  It does not read files that are outside compound assets.

In the format metadata annotation:

* `resourceProperties` holds the `format`, `formatVersion`, `sourceFile`, `title`, `description`, `memberCount`, `fieldCount`, `truncated` and `bytesRead`, followed by the properties that the file declares.  The Folder Survey Service adds the `relativePath` and `compoundAssetRule` of the compound asset.
* `jsonProperties` holds the whole description: the properties, the members (the files, groups or stages that the file names) and any notes.

In the declared schema annotation, `schemaName` is the title of the file, `schemaType` is the format and `jsonProperties` lists each field with its container, data type, shape and description.  The schema is what the file declares.  The data is not read to check it.

A file that has a matching name but is not in the format is ignored.  A file that is malformed, or that cannot be read, is reported with a note that says why; the survey carries on.  If the byte budget is used up, the description holds what was read so far, `truncated` is `true` and a note says so.  The HDF5 extractor does not read groups or attributes that are held in a fractal heap (dense storage), which some files with many objects use; it adds a note when it meets one.

The KPI values extractor reads the few named results that a simulation run, experiment or pipeline writes beside its data.  Each value is in `resourceProperties` as `value.NAME`, with its unit as `unit.NAME`.  The *ODCS Contract Evaluator* reads these properties to check the file against its data contract without opening the file again - see [Enforcing a data contract](/content-packs/bitol-content-pack/overview/#enforcing-a-data-contract).

The extractors are controlled by two request parameters, on both surveys:

* `formatExtraction` is `EXTRACT` by default.  `NONE` turns the extractors off, so that no file is opened.
* `formatByteBudget` is the most bytes read from one file.  The default is 1048576 (1 MiB).

The Folder Survey Service reads the files again on each survey, including a survey that [skips an unchanged directory](#surveying-only-what-has-changed), so the annotations for an unchanged compound asset are the same each time.

## Keeping directories to a standard layout

Many directory trees are meant to follow a pattern.  For example, a simulation campaign has a directory for each design point, and each of those holds an input deck, a solver log and a results file.  Egeria can record that pattern as a *layout standard*, check a directory against it, and report what is missing, misplaced or badly named.

A layout is a [*DataFolderLayoutSpecification*](/types/5/0583-Folder-Layout-Semantics/#datafolderlayoutspecification-entity) with a [*PathSegmentSpecification*](/types/5/0583-Folder-Layout-Semantics/#pathsegmentspecification-entity) for each kind of file or directory, and relationships that say which are allowed, required or left unchecked in each directory.  It is typically kept in a data dictionary.  A simple layout is easiest to read as a template, with one path per line:

```
# Simulation campaign
campaign={id}/ [multiple]
campaign={id}/dp={n}_pressure={p}/ [multiple]
campaign={id}/dp={n}_pressure={p}/deck.inp [role=input deck]
campaign={id}/dp={n}_pressure={p}/solver.log [role=solver log]
campaign={id}/dp={n}_pressure={p}/kpis.json [role=results summary]
campaign={id}/dp={n}_pressure={p}/restart_{step:\d+}.bin [optional] [multiple]
```

* A path that ends in `/` is a directory.
* `{name}` matches any text and `{name:regex}` matches a regular expression.  Everything else must match exactly.
* A file or directory is required, and may occur once, unless it is flagged `[optional]` or `[multiple]`.
* `[role=...]` records what the file or directory is for.

A specification can say more than a template can.  See [0583 Folder Layout Semantics](/types/5/0583-Folder-Layout-Semantics) for the full model.

* A directory with at least one *AllowedPathSegment* is *closed*: a file or directory that matches none of its segments is a violation.  A directory with none is *open*, and only its *RequiredPathSegment* rules are checked.
* A *RequiredPathSegment* can be conditional (*whenPresent*, *whenAbsent*), or ask for one match for each combination of token values found elsewhere in the directory (*forEachTokens*).
* An *UncheckedPathSegment* names files and directories in a closed directory that are counted but not checked.
* A token such as `{p}` can be described by a [*DataField*](/types/5/0580-Data-Dictionaries), linked to the segment with *PathSegmentToken*.  The data field's [*DataClass*](/types/5/0540-Data-Value-Specifications) supplies the patterns and values that the token may take, and the same data field used on two segments says that their values are the same data.
* A file name that is an ordered list of labelled values, such as `sub-01_ses-02_task-rest_bold.nii.gz`, is described by a segment with a *tokenSeparator*.  Each of its *PathSegmentToken* relationships gives the key of a token, whether it is optional, and when it applies.  See [Names made up of a list of tokens](/types/5/0583-Folder-Layout-Semantics/#names-made-up-of-a-list-of-tokens).
* A file segment can be linked to a [*DataStructure*](/types/5/0580-Data-Dictionaries) with *PathSegmentContent* to say which fields the content of the file must have.  See [Checking what is inside a file](#checking-what-is-inside-a-file).
* A specification can extend another with *DataFolderLayoutExtension*.

To give a folder a layout standard, create a [*LayoutStandardRule*](/types/4/0438-Naming-Standards/#layoutstandardrule-entity), link it to the specification with *DataFolderLayoutDefinition*, and link each folder to the rule with *GovernedBy*.  The layout is shared by all of those folders.  The rule's *enforcementMode* is `enforced` (the default) or `advisory`.

!!! info "The directory schema records what was found"
    The [*DirectorySchemaType*](/types/5/0538-Directory-Schemas/#directoryschematype-entity) attached to a folder is not a layout standard.  It records the path names that were found beneath the folder - see [Recording the path names that were found](#recording-the-path-names-that-were-found).

The **Folder Survey Service** uses the layout standards each time it surveys the folder.  Its `layoutAnalysis` request parameter controls what it does:

* `VALIDATE` (the default) checks the directory against each of its layout standards, and does nothing if it has none.
* `VALIDATE_OR_PROPOSE` also proposes a layout for the surveyed directory if it has none.
* `NONE` turns layout analysis off.

### Several layout standards for one folder

As with any [governance definition](/types/4/0401-Governance-Definitions/#governedby-relationship), a folder can be governed by more than one *LayoutStandardRule*, and every one of them applies.  The survey checks the folder against each rule in turn and reports the results of each separately.  For example, a campaign folder might follow a shared campaign layout and also a records-management rule that asks for a `README.md` at the top of every project folder.

* The layouts for a rule are the *DataFolderLayoutSpecifications* that it is linked to with *DataFolderLayoutDefinition*.  A rule with more than one is checked against each, and reported separately.  A rule with none is ignored.
* Each rule keeps its own *enforcementMode*.  An enforced rule and an advisory rule can share one specification: the enforced rule raises requests for action, and the advisory rule only reports a score.
* A rule linked to the folder more than once is checked once.  Any type of governance definition that is linked to a specification is a layout standard; one that is not, such as a *NamingStandardRule*, is ignored by the layout analysis.

### Layout standards on nested folders

A folder nested inside the surveyed folder can have layout standards of its own - a shared *design point* layout for each `dp=...` directory in a campaign, say.  If the nested folder is catalogued as a [*FileFolder*](/types/2/0220-Files-and-Folders) and linked to its parent's *FileFolder* with the *FolderHierarchy* relationship, as the folder cataloguers do, the survey finds it and checks it against each of its own layout standards, in the same way as the surveyed folder.

* The survey follows *FolderHierarchy* down from the surveyed folder through every level.  A nested *FileFolder* is matched to its directory on disk by the last segment of its *pathName* (or its *resourceName* if it has no *pathName*).  A catalogued folder that is no longer on disk is skipped.
* Folders with no layout standard of their own are passed through, so layout standards further down the tree are still found.
* A directory that is not catalogued cannot have layout standards of its own.  It is still covered by the layout standards of the folders above it.
* The nested folder is checked against its own directory tree.  The offending paths in its violations are inside it.
* The annotations for a nested folder are associated with its *FileFolder* (through *AssociatedAnnotation*) and reported in the survey report of the surveyed folder.  The requests for action it raises target the nested folder, with the action target name `nestedDirectory`.  For the surveyed folder the action target name is `surveyedDirectory`.
* A layout is only ever proposed for the surveyed folder, not for the folders nested in it.
* A problem reading the layout standards of one folder is logged and that folder is skipped; the other folders are still checked.

### What the survey reports

For each layout standard it checks, the survey creates a [*DirectoryStructureAnnotation*](/types/6/0615-Schema-Extraction/#directorystructureannotation-entity) with the *conformanceScore*: the percentage of the files and directories checked that conform.  Its *annotationSubject* is the qualified name of the *LayoutStandardRule* (followed by the qualified name of the specification, if the rule has more than one), and its *jsonProperties* name the specification, the rule and the enforcement mode.  The violations are listed in its *jsonProperties*, each with the identifier of the rule that it breaks: the *label* of the *AllowedPathSegment* or *RequiredPathSegment* relationship.  There are eight types:

| Violation | Meaning | annotationType of its PathViolationAnnotation |
|---|---|---|
| `MISSING_REQUIRED` | A required file or directory is not there. | `Missing Required Path` |
| `UNEXPECTED_FILE` | A file in a closed directory does not match any pattern for it. | `Unexpected File` |
| `UNEXPECTED_DIRECTORY` | A directory in a closed directory does not match any pattern for it.  It is reported once and its contents are not checked. | `Unexpected Directory` |
| `MISNAMED` | A file or directory has the fixed text of a pattern, but a token value that is not valid - `dp=abc_pressure=150` where the design point must be a number, for example. | `Misnamed Path` |
| `TOO_MANY` | More than one file or directory matches a pattern that is not flagged `[multiple]`. | `Too Many Path Matches` |
| `MISSING_CONTENT_FIELD` | A file does not have a field that its content must have. | `Missing File Field` |
| `INVALID_CONTENT_VALUE` | A field in a file is empty, too short, or has a value that its data class does not allow. | `Invalid File Field` |
| `UNREADABLE_CONTENT` | A file whose content is described is too big to read, cannot be parsed, or is not a JSON object. | `Unreadable File Content` |

A file whose name is made up of a list of tokens is `MISNAMED` when it uses one of the keys of the segment, or ends with one of its suffixes, but does not follow the rules for the tokens: a token is out of order, a required token is missing, or a value is not allowed where the file is.

Files whose names start with a dot are ignored, unless the layout has a pattern for the directory that starts with a dot.  The contents of a directory are checked only if the layout describes them.

If the layout is enforced - the *enforcementMode* of its rule is not `advisory` - the survey also creates a [*PathViolationAnnotation*](/types/6/0690-Request-For-Action/#pathviolationannotation-entity) for each violation.  This is a request for action that names the rule, the offending path and the expected pattern.  Its *annotationType* is the kind of violation, shown in the table above, and its *annotationSubject* is the qualified name of the rule followed by the canonical path name of the offending file or directory.  For a missing file or directory, which has no path of its own, the path is that of the directory it is missing from, followed by the expected pattern.  The rule is part of the subject because the same path can break more than one rule.  So a violation that is found again by a later survey updates the same annotation, and the annotations of different rules, and of different folders, are kept apart.  The `maxPathViolations` request parameter (default 100) limits how many are created; every violation still counts in the score.  A layout with an advisory rule produces the score and the list of violations only.

### Checking what is inside a file

A layout can say which fields a file must have, as well as where the file must be.  Link the file's *PathSegmentSpecification* to a [*DataStructure*](/types/5/0580-Data-Dictionaries) with *PathSegmentContent*, and add a *DataField* to the data structure for each field:

* The *displayName* of the data field is the name of the field in the file.
* Set *isNullable* to false, or *minimumLength* to more than zero, if the field must be present with a value.
* Link the data field to a *DataClass* with *dataPatterns* or a *valueList* to say what its value must look like.

The survey opens each file that matches the segment and looks for the fields.  It reads the top-level fields of JSON files (files whose names end in `.json`) of up to 1 MB.  A file in another format is not opened, so a data structure can be linked to a segment as documentation without causing violations.  The content of a field that is a list or an object is not checked, other than that it is not empty when the field is required.

The **Data Files Monitor** does not open files, so it does not check their content.

### Proposing a layout

With `layoutAnalysis` set to `VALIDATE_OR_PROPOSE`, a directory with no layout standard is examined to see what layout it follows.  The survey groups the directories that sit in the same place in the tree and have the same kind of name (for example `run_001`, `run_002`, ...), finds the set of files and directories that most of them share, and writes that as a template in the *proposedTemplate* of a *DirectoryStructureAnnotation*.  The *homogeneity* is the percentage of those directories that share the structure, and the directories that differ are listed in *jsonProperties*.  The annotation's *confidence* is the homogeneity, reduced when there are fewer than five directories to compare.

A proposal is for a steward to review.  Nothing is checked against it until it is adopted as the folder's layout standard.

### Adopting a proposed layout

The **Adopt Directory Layout** governance action service turns a proposal into the folder's layout standard.  It creates a *DataFolderLayoutSpecification* for the layout and a *LayoutStandardRule* that is linked to it, and links the folder to the rule with *GovernedBy*.  Other folders can then be linked to the same rule.  It is run with the `adopt-directory-layout` request type of the *FileGovernance* engine in the [Files content pack](/content-packs/files-content-pack/overview).  The action target is the folder, in which case its most recent proposal is used, or the *DirectoryStructureAnnotation* that holds the proposal.

| Request parameter | Effect |
|---|---|
| `enforcementMode` | The enforcement mode (`enforced` or `advisory`) of the *LayoutStandardRule* that is created for the layout.  The default is `advisory`. |
| `versionIdentifier` | The version identifier of the *DataFolderLayoutSpecification* that is created.  It is part of the qualified name of the specification and of its path segments, so that more than one version of a layout can be in use at one time.  The default is `1.0`. |
| `minimumHomogeneity` | The lowest homogeneity (0-100) that a proposal must have to be adopted.  The default is 0. |
| `layoutTemplate` | A layout template to adopt in place of the proposal.  Use it when the steward has corrected the proposal. |

The service produces one of these guards:

| Guard | Meaning |
|---|---|
| `layout-adopted` | The layout is now the folder's layout standard.  In a governance action process, the new *DataFolderLayoutSpecification* is passed to the next step as the `directoryLayout` action target, and the new rule as `layoutStandardRule`. |
| `no-proposed-layout` | No layout has been proposed for the folder and none was supplied. |
| `homogeneity-too-low` | The proposal's homogeneity is lower than `minimumHomogeneity`. |
| `layout-already-defined` | The folder already has a layout standard.  It is not changed. |
| `invalid-request-parameter` | A request parameter could not be used.  Nothing is changed. |
| `invalid-action-target-type` | The action target is not a folder or a proposed layout. |
| `no-targets-detected` | No action target was supplied. |

The next survey of the folder checks it against the adopted layout.

### Recording the path names that were found

The **Data Files Monitor Integration Connector** uses the same layout specifications as it catalogues the files in a directory.  At each refresh it reads the specifications of the governance definitions that govern the directory's *FileFolder* and matches each file and directory that it finds against them.  It does not report violations: that is the job of the survey.

* The path names that were found are recorded in a [*DirectorySchemaType*](/types/5/0538-Directory-Schemas/#directoryschematype-entity) attached to the *FileFolder* with the *Schema* relationship, and linked to each specification with *DirectorySchemaTypeDefinition*.  The connector creates it if the folder has no schema.
* There is one [*PathSegmentAttribute*](/types/5/0538-Directory-Schemas/#pathsegmentattribute-entity) for each path segment specification that was matched in a directory, however many files or directories matched it.  It is linked to the specification with *PathSegmentDefinition*, and its *multiple* attribute says whether more than one match was found.
* A file or directory that the specification does not allow has a *PathSegmentAttribute* of its own, named after it, with no *PathSegmentDefinition*.  So the path names that do not follow the layout can be seen in the schema.  Up to 25 are recorded for each directory.
* A token whose *PathSegmentToken* relationship has *recordValue* set to true has its value recorded as a [*LiteralDataValue*](/types/2/0208-Data-Values).  There is one for each value of each data field.  It is linked to the data field with *DataFieldValue*, to the data field's data class with *DataValueAssignment*, and to each catalogued file (or compound asset) whose path includes the value with *ProcessingVariable*, labelled with the token's name.  The files of every design point that ran with `pressure=150` are then linked to the same data value.
* The *artifactRole* of the matching path segment specification is recorded in the *artifactRole* attribute of the catalogued file.  This is the case whether or not the file is catalogued from a template.  A file that is already catalogued is updated if the layout gives it a different role; a role that is already set is left alone when the layout does not supply one.  A *FileFolder* that is catalogued for a directory, and a directory that is catalogued as a single data set, take the role of the directory's segment.  A group of files that is catalogued as a single data set takes a role only when every file in the group has the same one.
* Each catalogued file, and each *FileFolder* catalogued for a directory, is linked to the *PathSegmentAttribute* for its path with a [*LineageMapping*](/types/7/0770-Lineage-Mapping) relationship labelled `path segment`.  The file is the source element and the *PathSegmentAttribute* is the target element.  So the files that match a pattern can be retrieved from the path segment, and the pattern (and through *PathSegmentDefinition*, the specification) can be retrieved from a file.  A directory that is catalogued as a single data set is linked to the path segment of the directory, and a group of files that is catalogued as a single data set is linked to the path segment of each of its files.  The link is removed when the file's catalog entry, or the path segment, is deleted.
* A *PathSegmentAttribute* is deleted, along with those nested in it, when none of the files or directories that matched it are found any more.  Nothing is deleted when the connector finds nothing that the layout describes, since that is what a directory that is temporarily unavailable looks like.

Set the connector's `folderLayoutMatching` configuration property to `NONE` to turn this off.

The next survey of the folder checks it against the adopted layout.

### Layouts written from published conventions

A layout does not have to be proposed by a survey.  Many communities publish their own conventions for how a directory tree is laid out: for example the [Brain Imaging Data Structure (BIDS)](https://bids-specification.readthedocs.io/) for neuroimaging data, Hive-style `key=value` partition folders, or the case directories of a simulation tool.

The Python client, [pyegeria](https://github.com/odpi/egeria-python), holds *layout profiles* that describe such conventions.  Its layout recognition uses them to say what a directory is (a simulation sweep, a dataset, a code repository) from the names and sizes of its files, and to check whether the tree conforms.  pyegeria can also publish the conformance part of a profile to Egeria as a *DataFolderLayoutSpecification*, and link it to a *LayoutStandardRule*.  The **Folder Survey Service** then checks the folder against it like any other layout standard.

[Resource Explorer](/user-interfaces/resource-explorer/overview) does this when you press **Publish to Egeria** beside the layout, on a file system's **Assessment** stage: it makes the layout from the profile you chose, shares it between every folder that uses the same profile, and links the folder to it through a *LayoutStandardRule*, `advisory` unless you choose `enforced`.  See [Checking a folder against a layout](/user-interfaces/resource-explorer/how-it-works#checking-a-folder-against-a-layout).

A specification can not say everything a profile can.  For example, it can not carry a rule that depends on reading a manifest file, or every rule about which files to hide.  Whatever the specification can not carry is listed, never guessed, so the survey's score is not mistaken for a full check of the convention.  The list can be recorded with the layout, in the *additionalProperties* of the *DataFolderLayoutSpecification*, as `sourceProfile`, `sourceVersion` and `notCarried`.

The layout profiles that ship with pyegeria, what each recognizes, whether it can be published as a specification and what that specification can not carry, are listed in pyegeria's [Layout standards and formats](https://github.com/odpi/egeria-python/blob/main/docs/layout-standards-and-formats.md) page.  That page also shows which pyegeria profiles recognize the same data sets as the [compound asset rules](#compound-asset-rules) above.  It is generated from the profiles, so it is kept up to date with each pyegeria release.

## Controlling who can see newly catalogued files

A directory often holds files that only some people should see.  When the folder for that directory is catalogued in one or more [governance zones](/features/governance-zoning/overview), the files that the *Data Files Monitor Integration Connector* catalogues beneath it are created in the same zones.

* The connector looks for the nearest catalogued folder above the new file.  It starts with the directory that holds the file and works up the directory tree.
* If that folder has zones, the new file is given exactly those zones.
* A directory beneath the monitored directory that is not yet catalogued is catalogued first, as a `FileFolder` with the zones of the folder above it.  A job that writes its results to a new sub-directory of a restricted directory, such as `postproc_attempt=02`, does not need to catalogue the sub-directory: the connector creates its folder in the zones of the restricted folder above, and then catalogues the files in the same zones.
* If there is no catalogued folder above the file, or it has no zones, the connector uses the zones from its `fallbackZones` configuration property.  This can be set for the connector as a whole, or for one catalog target.

The zones are set by the request that creates the `DataFile` asset.  There is no time when the file is in the catalog but visible outside of its zones.

Zones are set when a file is catalogued.  If the zones of a folder are changed later, for example when it is published, the zones of the files that are already catalogued do not change with it - unless the change is cascaded.

### Changing the zones of a folder and everything in it

The *Zone Publisher* governance action service (request type `set-zone-membership` in the [core content pack](/content-packs/core-content-pack/overview)) changes the zones of a folder and of everything catalogued beneath it in one governance action when its `cascade` request parameter is `true`.

* The cascade follows the *FolderHierarchy*, *NestedFile* and *CollectionMembership* relationships, so it reaches the folders and files at every level beneath the folder.
* A folder or file that is in a protected zone is left where it is, with everything beneath it.  The protected zones come from the `protectedZones` request parameter, which defaults to `quarantine`.  Publishing a folder therefore does not release a file that has been quarantined.
* The engine action is the audit record.  Its completion message (`GOVERNANCE-ACTION-CONNECTORS-0066`) says how many elements were changed, how many were already in the right zones and how many were protected.

Each new file is linked to the folder for the directory that holds it with a [*NestedFile*](/types/2/0220-Files-and-Folders) relationship, and each new folder is linked to its parent folder with *FolderHierarchy*.  The catalog therefore shows the same tree as the file system.  The connector follows these links to find the files and directories that have been removed, so that their assets are archived or deleted when it next refreshes.

## When files go missing

Storage is not always there.  A network mount that is briefly unavailable looks exactly like a deleted directory, and a catalog that removed every entry beneath it would lose the governance metadata attached to them.  The *Data Files Monitor Integration Connector* therefore treats one absence as a finding, not a fact.

* The first refresh that can not find a catalogued file, directory or compound asset keeps the catalog entry and reports the absence.  The report is a [*RequestForActionAnnotation*](/types/6/0690-Request-For-Action) with the annotation type *Missing Resource*, in a survey report attached to the catalog entry.  It records the path name and when the resource was first found to be missing.
* If the next refresh also finds it missing, the catalog entry is archived (given the [*Memento*](/concepts/memento) classification) or deleted, according to the connector's configuration.
* If the resource is back, the report is withdrawn and nothing else changes.
* A missing directory is reported once, on its folder.  The entries for its contents are removed with the folder when its absence is confirmed.

A steward can settle the matter without waiting.  The *Missing Resource Resolver* governance action service in the [core content pack](/content-packs/core-content-pack/overview) is called with the annotation, or the catalog entry, as its action target:

* `confirm-missing-resource` archives the catalog entry, and the entries beneath it, straight away.
* `dismiss-missing-resource` keeps the catalog entry.  The connector then leaves it alone until the resource returns.

Either way, the decision, who made it and when are recorded on the annotation.

Set the connector's `missingResourceConfirmation` configuration property to `IMMEDIATE` to remove a catalog entry the first time its file is missing, as earlier releases did.

## How long has a folder been dormant?

The measurements that the *Folder Survey Service* reports for a folder, and for a compound asset, include the evidence for judging how long it has been dormant:

* `lastFileModificationTime` - the modification time of the file changed most recently.
* `oldestFileModificationTime` - the modification time of the file left unchanged for the longest.
* `dormancyEvidence` - `measured` when those times were read from the file system; `notEstablished` when the file system did not supply them, or there are no files.

A survey never invents a time.  Some file systems return zero (1 January 1970) for a modification time that they do not have.  That is ignored: reporting it would make the folder look decades old, and using the time of the survey in its place would make it look freshly changed.  When the dormancy is not established, no times are reported.  The *File Survey Service* reports `dormancyEvidence` for a single file in the same way.

## Sealing results that must not change

Some content is finished: the approved results of a simulation campaign, a released data set, the files behind a regulatory submission.  From then on, any change to it is a problem to be explained, not an update to be catalogued.  Egeria records this with a *seal*.

Sealing a directory reads every file in it, and in the directories beneath it, and writes a *manifest*: a JSON file that lists each file with its size, last modified time and SHA-256 content hash.  The catalog entry for the directory is given the [*Sealed*](/types/2/0265-Analytics-Assets/#sealed-classification) classification, which records when and by whom it was sealed, where the manifest is, and the hash of the manifest.  A single file is sealed in the same way.

To seal content, run one of these request types from the [Files Content Pack](/content-packs/files-content-pack/overview) with the catalog entry as the action target:

* `seal-folder` - seals a directory (the *Folder Survey Service* with `sealAction=SEAL`).
* `seal-file` - seals a file (the *File Survey Service* with `sealAction=SEAL`).

| Request parameter | Purpose |
|---|---|
| `sealManifestDirectory` | Where the manifest is written.  It must be outside the content being sealed, somewhere that later surveys can read and that the people working on the content can not write to.  The default is `seals`, beneath the working directory of the engine host. |
| `sealElementGUID` | With `seal-folder`: seal a catalogued file, directory or [compound asset](#treating-many-files-as-one-data-set) beneath the surveyed directory, rather than the surveyed directory itself.  This is how the results of one run are sealed inside a campaign that goes on being surveyed as a whole. |

The manifest is named after the catalog entry and the time of sealing.  It is written once.  The survey never writes inside the sealed content.

```json
{
  "manifestVersion" : 1,
  "sealedElementGUID" : "f1a8f6c8-0b0e-4a43-8f0f-1f4b1c3f8f10",
  "rootPathName" : "/data/campaign-7/dp-003/results",
  "algorithm" : "SHA-256",
  "sealedTime" : "2026-12-03T19:40:12.345Z",
  "sealedBy" : "garygeeke",
  "memberCount" : 2,
  "totalSize" : 48211,
  "members" : [ {
    "path" : "kpis.json",
    "size" : 211,
    "lastModified" : 1796326812000,
    "hash" : "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08"
  }, {
    "path" : "pressure/field.dat",
    "size" : 48000,
    "lastModified" : 1796326810000,
    "hash" : "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae"
  } ]
}
```

### Every survey verifies the seal

From then on, every file or folder survey that covers sealed content compares it with its manifest.  A folder survey verifies the surveyed directory, if it is sealed, and every sealed file, directory and compound asset catalogued beneath it.

The `sealVerification` request parameter sets how thorough the comparison is:

| Value | What is compared | Cost |
|---|---|---|
| `QUICK` (default) | The names, sizes and last modified times of the members, and that no file has been added. | No file is opened. |
| `FULL` | The names and sizes, the content hash of every member, and that no file has been added. | Every file is read. |
| `NONE` | Nothing.  The seal is left as it is. | |

In both cases, the manifest itself is checked first against the hash recorded in the classification.

The result is recorded in three places:

* The *Sealed* classification is updated with the status, the time, who asked for the survey and the level of the verification.
* The survey report has a *Seal Verification* annotation for each seal, with the status and the number of members checked, changed, missing and added.
* If the seal is not intact, the survey report has a *Broken Seal* [*RequestForActionAnnotation*](/types/6/0690-Request-For-Action), linked to the sealed element with a *RequestForActionTarget* relationship named `sealedElement`.  Its `actionProperties` include `severity=high` and `findingType=integrity`; its `jsonProperties` name up to 100 of the members affected in each of `changedMembers`, `missingMembers`, `addedMembers` and `unreadableMembers`.  The audit log has message `SURVEY-ACTION-SERVICE-0024`.

| Status | Meaning |
|---|---|
| `INTACT` | Every member is present and matches the manifest. |
| `CHANGED` | A member is different, a file has been added, or the manifest is not the one written when the content was sealed. |
| `MISSING_MEMBERS` | A member can not be found.  This is reported in preference to `CHANGED` when both are true; the annotation lists both. |
| `NOT_VERIFIED` | The comparison could not be made: the manifest can not be read, or (in a full verification) a member can not be read.  This is also reported as a request for action, because removing the manifest must not be a way to silence the finding. |

!!! attention "What a quick verification can and can not tell you"
    A quick verification does not open the files.  It will not notice a file that has been rewritten with content of the same length and had its modification time put back; only a full verification will.  It will, on the other hand, report `CHANGED` for a file whose modification time is different although its content is the same - for example, after the files have been restored from a backup.  When a quick verification reports a broken seal, run a full verification to find out whether the content itself has changed.  Plan a full verification at an interval that suits the importance of the content.

### A seal is never replaced by a survey

Asking to seal content that is already sealed does not make a new seal: the survey gives the existing seal a full verification instead.  To seal content afresh - for example, after an authorized correction - a steward first removes the *Sealed* classification through the [Classification Explorer API](/services/omvs/classification-explorer/overview).  The removal is recorded in the history of the catalog entry, and the original manifest is left where it is.

A seal is a different thing from the [change fingerprint](#surveying-only-what-has-changed) that the folder survey uses to skip unchanged directories.  The change fingerprint is a cheap way to avoid work and is expected to change.  A seal is evidence, and is expected never to.

Content that is sealed by another tool can be given the *Sealed* classification through the Classification Explorer API.  Egeria's surveys verify it if its `manifestReference` is a manifest file in the format above.

## Separating the content that matters from the clutter

Most of the files in a working directory tree are not the content it exists to hold.  They are logs, checkpoints, temporary files, backups and build output.  The *Data Files Monitor Integration Connector* attaches a [*ContentRelevance*](/types/2/0265-Analytics-Assets/#contentrelevance-classification) classification to the files that it recognizes as one of these, so that searches and lineage graphs can leave them out.

The classification has a *relevanceClass*, the *basis* for choosing it (the name of the rule) and the rule's *confidence*.  The [Files Content Pack](/content-packs/files-content-pack/overview) supplies a starter set of rules:

| Rule | Relevance class | Recognizes | Confidence |
|---|---|---|---|
| `05-audit-files` | `audit` | Files named `*.audit`, `*.sig`, `*.asc`, `*.sha256`, `*.sha512`, `*.md5`, `audit*.log` | 60 |
| `10-scratch-files` | `scratch` | Files named `*.tmp`, `*.temp`, `*.swp`, `*.lock`, `~*`, `*~`, `.#*`, `*.part`, `.DS_Store`, `Thumbs.db` | 90 |
| `15-scratch-directories` | `scratch` | Files beneath a directory named `tmp`, `temp`, `scratch`, `.cache`, `__pycache__`, `.ipynb_checkpoints` | 80 |
| `20-backup-files` | `archive` | Files named `*.bak`, `*.backup`, `*.old`, `*.orig`, `copy_of_*`, `copy of *`, `*.tar`, `*.tar.gz`, `*.tgz`, `*.tar.bz2`, `*.7z` | 70 |
| `25-backup-directories` | `archive` | Files beneath a directory named `backup`, `backups`, `archive`, `archives`, `copy_of_*`, `copy of *` | 70 |
| `30-checkpoint-files` | `intermediate` | Files named `*.chk`, `*.ckpt`, `*.checkpoint`, `*.restart`, `*.rst` | 70 |
| `35-checkpoint-directories` | `intermediate` | Files beneath a directory named `checkpoint`, `checkpoints`, `restart`, `restarts`, `intermediate` | 70 |
| `40-generated-files` | `generated` | Files named `*.log`, `*.out`, `*.err`, `*.pyc`, `*.o`, `*.class` | 70 |
| `45-generated-directories` | `generated` | Files beneath a directory named `build`, `target`, `dist`, `node_modules`, `logs`, `log` | 70 |
| `50-derived-directories` | `derived` | Files beneath a directory named `plots`, `figures`, `thumbnails`, `postProcessing`, `post-processing` | 50 |
| `60-supporting-files` | `supporting` | Files named `README*`, `LICENSE*`, `NOTICE*`, `CHANGELOG*` | 60 |

No rule assigns `primary`.  A file that no rule matches is left without the classification, and is never hidden.

A rule has a `relevanceClass`, a `confidence` and one or both of `fileNames` and `directoryNames`.  Each is a comma-separated list of patterns, where `*` matches any characters, `?` matches one character and `[0-9]` matches one of a range of characters; the match ignores case.  `fileNames` is tested against the name of the file.  `directoryNames` is tested against the name of each directory between the monitored directory and the file, so the name of the monitored directory itself, and of the directories above it, never matter.  When a rule has both, both must match.

The rules are stored in open metadata as [valid metadata values](/guides/planning/valid-values/overview) for the property name `contentRelevanceRule`.  The preferred value is the name of the rule and the conditions are its additional properties.  The rules are used in name order, and the first rule that matches is used; this is why the names of the starter rules begin with a number.  To add a rule for everyone, add a valid metadata value.

To add a rule for one connector, or one catalog target, use the `contentRelevanceRules` configuration property.  It holds one rule per line, or rules separated by `|`.  A rule with the same name as a stored rule replaces it.

```
12-solver-scratch: relevanceClass=scratch; directoryNames=processor*; confidence=75
```

Set `contentRelevanceAssignment` to `NONE` in the same place to turn the assignment off.

The connector adds the classification only to a file that does not have one.  A relevance class set by a steward, through the [Classification Explorer API](/services/omvs/classification-explorer/overview), is therefore never replaced; nor is one that the connector set earlier, so a change to the rules applies to the files catalogued after it.

!!! tip "Many scratch files are not catalogued at all"
    The connector only catalogues the files whose type it recognizes from the [file reference data](#understanding-file-content-through-egerias-file-reference-data), unless its `catalogAllFiles` configuration property is set.  The rules for file names such as `*.tmp` therefore matter most when everything is catalogued.  The rules for directories apply to every catalogued file beneath them.

To leave the clutter out of a search, list the relevance classes in the `skipContentRelevanceClasses` option of the request:

```json
{
  "class" : "SearchStringRequestBody",
  "searchString" : "pressure",
  "skipContentRelevanceClasses" : [ "scratch", "generated", "intermediate" ]
}
```

The response has a `hiddenElementCounts` map beside its elements, with an entry for each class listed, saying how many elements matching the search were left out:

```json
{
  "hiddenElementCounts" : { "scratch" : 412, "generated" : 97, "intermediate" : 0 }
}
```

The same option on a request for a lineage graph stops the graph at a hidden element, and the graph's `hiddenElementCounts` says how many elements it stopped at.  Anything that is only reachable through a hidden element is not in the graph and is not counted, so treat each count as a place where the graph was cut short rather than as the number of elements missing.

## Knowing what can be regenerated

Much of the content in a file estate was produced by a job from other content.  If the job and its inputs are still there, the content can be produced again, and that changes how long it is worth keeping, whether it needs backing up and how many copies are needed.  The *Regenerability Assessor* governance action service in the [core content pack](/content-packs/core-content-pack/overview) works this out from the lineage and records the answer in the [*DerivedData*](/types/2/0265-Analytics-Assets/#deriveddata-classification) classification.

Run the `assess-regenerability` request type of the Stewardship Engine with a file, a folder, a data set or a collection as its action target.  For each element, the service:

* Finds its *recipe*: the process that supplies it through a [*DataFlow*](/types/7/0750-Data-Passing) relationship.  When the lineage is attached to one run of a job, as the [Open Lineage Cataloguer](/egeria-solutions/leveraging-open-lineage/overview) does it, the recipe is the job rather than the run.  If several processes write the element, the recipe is the one that ran successfully most recently.
* Counts the recipe's direct inputs - the data that flows into it - and sorts them into three:
    * *present* - the input is in the catalog and something has looked for it: it, or a folder above it, is a catalog target of an integration connector, or it has a survey report.
    * *missing* - the input is archived (it has the [*Memento*](/concepts/memento) classification) or deleted, or a steward has confirmed a report that it is [missing](#when-files-go-missing).
    * *not measured* - nobody has looked for the input, or it is reported as missing and the report has not been settled.
* Sets *regenerable* to `YES` when every input is present; to `NO` when an input is missing, or the recipe itself has been archived; and to `NOT_ESTABLISHED` otherwise.  The service never assumes that an input it has no evidence for is there.
* Sets the *regenerationCostHint* to the elapsed time of the recipe's last successful run, when the lineage records one.  It is left unset otherwise; the service does not guess.

An element that no process produces is not classified, unless its [*ContentRelevance*](#separating-the-content-that-matters-from-the-clutter) says that it is derived, generated or intermediate, in which case its regenerability is recorded as not established.

The service looks only at the recipe and its direct inputs.  It does not ask whether a missing input could itself be regenerated.

By default, the service also assesses the folders and files beneath a folder, the content of a data set and the members of a collection.  Set the `assessMembers` request parameter to `false` to assess only the action targets, and `maxElements` to change the limit of 5000 elements in one request.

An assessment is only as current as the last time the service ran.  Run it again after the lineage or the files change - for example from a [governance action process](/concepts/governance-action-process) that follows the cataloguing of a folder.  An assessment that has not changed is not written again, so repeating the request does not add versions to the elements.

A steward who knows more than the lineage says can set the classification through the [Classification Explorer API](/services/omvs/classification-explorer/overview).  The service recognizes its own assessments by their *basis* and leaves any other alone, completing with the `steward-assessment-kept` guard.

The guards that the request completes with say what it found: `regenerable`, `not-regenerable`, `regenerability-not-established`, `not-derived`, `steward-assessment-kept` and `no-targets`.  The audit log has message `GOVERNANCE-ACTION-CONNECTORS-0068` for each assessment recorded.

## Finding the copies of a directory

Directories get copied - `copy_of_dp003`, `backup_2024`, `results_old` - and the copies outlive the reason for making them.  Egeria finds them from the content of the files, so it does not matter what a copy is called, where it is or when it was made.

It takes two steps, because one needs access to the files and the other needs the whole catalog.

**The survey records content fingerprints.**  Run the `fingerprint-folder` request type of the File Survey Engine on a catalogued directory, or add `contentFingerprints=RECORD` to the request parameters of any folder survey.  Because it reads every file, `fingerprint-folder` is only run when it is asked for: it is not one of the surveys listed for the *File System Directory* technology type, so [Liskov](/patterns/harvest-and-publish/overview/#the-liskov-data-sharing-hub-manager) and other automation that runs a technology type's surveys do not start it.  The *Folder Survey Service* reads every file beneath the directory and records:

* For each catalogued file, the SHA-256 hash of its content, in its *fingerprint* property (with `SHA-256` in *fingerprintAlgorithm*).
* For the surveyed directory, and each directory and [compound asset](#treating-many-files-as-one-data-set) catalogued beneath it, a fingerprint that is the hash of the relative paths and content hashes of all of the files beneath it - catalogued or not.  Two directories with the same fingerprint hold the same files with the same content.

The survey report has a *Content Fingerprint* annotation that records the fingerprint of the surveyed directory and how many files were read.  The audit log has message `SURVEY-ACTION-SERVICE-0029`.

Fingerprints are not recorded by default because every file is read.  A fingerprint that has not changed is not written again, so repeating the survey adds a version only to the elements whose content changed.  A directory with a file beneath it that can not be read has no fingerprint, and loses the one it had, because its content is not known.  Symbolic links are not followed and empty directories have no fingerprint.

**Mendel compares them.**  On each refresh, the [Mendel Automated Duplicate Manager](/features/duplicate-management/overview/#linking-the-copies-of-a-folder) compares the fingerprints across the catalog and links each pair of copies with a [*PeerDuplicateLink*](/types/4/0465-Duplicate-Processing/#peerduplicatelink) relationship.  The link says whether the copy is `IDENTICAL`, a `SUBSET` or has `DIVERGED`, which directory is likely to be the original (the one whose files were created first), and how many files matched, differed and were only in one of them.

The link is evidence for the people deciding which copies to keep.  It stays at `DISCOVERED`: Egeria does not treat a copy as a duplicate catalog entry, so the two directories are not combined.  When a later survey shows that the copy has changed, the link is updated, and it is withdrawn if the two are no longer copies.

Use it with [regenerability](#knowing-what-can-be-regenerated) and [content relevance](#separating-the-content-that-matters-from-the-clutter): an identical copy of content that is sealed elsewhere, or that can be regenerated, is a candidate for removal.

!!! tip "Fingerprints need the directories to be catalogued"
    The comparison is between catalogued directories.  The *Data Files Monitor Integration Connector* catalogues each sub-directory that holds a catalogued file, so monitor the directory tree before surveying it.

## One identity for files seen from many machines

Shared storage is often mounted in a different place on each machine that uses it: `/srv/hpc` on the machine that writes the files, `/mnt/hpc` on a workstation, `/data` inside a container.  The catalog needs one asset for each file, and the lineage and survey results from every machine attached to it.  Egeria does this by recording a *canonical path name* that does not depend on any machine's mount point.

* Catalogue a [*FileSystem*](/types/0/0056-Resource-Managers) for the storage, with its `canonicalMountPoint` (the start of the path names to use in the catalog) and its `localMountPoint` (where the machine running the connector mounts it).  The same two values can be set as configuration properties of the files integration connectors.
* The *Data Files Monitor Integration Connector* records the canonical path name of each file, folder and compound asset in both `pathName` and `resourceName`, and the OpenLineage namespace in `namespacePath`.  The namespace is `file` unless the connector's `openLineageNamespace` configuration property says otherwise.  Together, `namespacePath` and `resourceName` are the element's OpenLineage identity.
* The *Folder Survey Service* writes the path names in its survey reports beneath the `pathName` of the folder it is surveying, so a survey run on any machine describes the files by their canonical path names.
* The [Open Lineage Cataloguer](/egeria-solutions/leveraging-open-lineage/overview) attaches lineage to the catalogued file when an event names it by its namespace and canonical path name.  Producers that report the path name that their own machine sees are also matched: set the cataloguer's `fileMatching` configuration property to `fileSystem` and it maps their path names through the mount points of the catalogued file systems.

This is the recommended pattern for a file estate that is shared between machines.  The result is one asset, and one node in the lineage graph, for each file.

A job often reads or writes a file inside a [compound asset](#treating-many-files-as-one-data-set), such as one chunk of a Zarr store.  The chunk is not catalogued, so the cataloguer attaches the lineage to the `DataFileCollection` for the compound asset and adds the path of the chunk to the *innerPaths* attribute of the lineage relationship.  Set its `bindToCompoundAssets` configuration property to `false` to catalogue each such file instead.

## Connectors for working with Files

Files provide storage for many types of data.  They are organized into folders (also known as directories on some operating systems).  Some connectors work with any type of file.  Other connectors are able to understand the content of specific types of file formats and so these connectors are organized by file type.

### Any type of File

* The [Basic File Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/basic-file-connector/README.md#basic-file-connector){ target=gh } provides support to read and write to a file using the Java File object.
* The [Move Copy File Provisioning Governance Action Service :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/governance-action-connectors/docs/move-copy-file-provisioning-governance-action-service.md){ target=gh } moves or copies files from one location to another and maintains the lineage of the action.

### File Folders (Directories)

* The [Basic Folder Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/basic-file-connector/README.md#basic-folder-connector){ target=gh } is for accessing the files within a folder (directory).
* The [Data Files Monitor Integration Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/integration-connectors/files-integration-connectors/README.md#data-files-monitor-integration-connector){ target=gh } maintains a `DataFile` asset for each file in the directory (or any subdirectory), classified using the file reference data described above.  When a new file is created, a new DataFile asset is created.  If a file is modified, the lastModified property of the corresponding DataFile asset is updated.  When a file is deleted, its corresponding DataFile asset is also deleted (or archived if it is still needed for lineage).
* The [Generic Folder Watchdog Governance Action Service :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/governance-action-connectors/docs/generic-folder-watchdog-governance-action-service.md){ target=gh } listens for changing `DataFile` assets linked to a specified `FileFolder` element and initiates governance actions when specific events occur. This may be for files directly linked to the folder or located in sub-folders.

### Data Folders

* The [Data Folder Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/data-folder-connector/README.md){ target=gh } is for accessing data that is stored as a number of files within a folder (directory).
* The [Data Folder Monitor Integration Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/integration-connectors/files-integration-connectors/README.md#data-folder-monitor-integration-connector){ target=gh } maintains a `DataFolder` asset for the directory.  The files and directories underneath it are assumed to be elements/records in the DataFolder asset and so each time there is a change to the files and directories under the monitored directory, it results in an update to the lastModified property of the corresponding DataFolder asset.

### CSV Files

* The [CSV File Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/csv-file-connector/README.md){ target=gh } is able to retrieve data from a Comma Separated Values (CSV) file where the contents are stored in logical columns with a special character delimiter between the columns.

### Parquet Files

* The [Parquet File Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/parquet-file-connector/README.md){ target=gh } describes the contents of an Apache Parquet file from its footer, and reads the rows of data in it.
* The [Parquet Tabular Data Set Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/parquet-file-connector/README.md#parquet-tabular-data-set-connector){ target=gh } reads a Parquet file that is catalogued as a tabular data set.
* The [Parquet Tabular Data Set Collection Connector :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/data-store-connectors/file-connectors/parquet-file-connector/README.md#parquet-tabular-data-set-collection-connector){ target=gh } reads a directory of Parquet files as a collection of tabular data sets.
* The [Parquet File Survey Service :material-github:](https://github.com/odpi/egeria/blob/main/open-metadata-implementation/adapters/open-connectors/file-survey-connectors/README.md#parquet-file-survey-service){ target=gh } catalogues the columns in a Parquet file and profiles the data in them.


## Related information

* [File System Normalization](/features/file-system-normalization/overview) - how directories and files are catalogued under a canonical path name.
* [File Type](/concepts/file-type) - the full list of file names and extensions recognized by Egeria's reference data.
* [Deployed Implementation Type](/concepts/deployed-implementation-type) - the broader technology categories that file types map to.
* [Open Survey Framework](/frameworks/osf/overview) - background on survey reports and annotations generally.

--8<-- "snippets/abbr.md"
