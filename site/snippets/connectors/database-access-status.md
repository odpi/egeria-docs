<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->

| Access Status          | Meaning                                                                                                              |
|------------------------|----------------------------------------------------------------------------------------------------------------------|
| **Surveyed**           | The schemas in the database were surveyed.                                                                           |
| **Partially Surveyed** | The schemas in the database were surveyed, but some of the information about them could not be read.                 |
| **Measured**           | Only the statistics about the database as a whole were gathered, because the survey stopped before its schemas.      |
| **No Access**          | The userId used by the survey does not have access to the database.                                                  |
| **Not Open**           | The database is not accepting connections.                                                                           |
| **Failed**             | An unexpected failure prevented the database from being surveyed.  The cause is in the audit log.                    |

A measurement that could not be read is left out of the annotation, so a value of zero always means that zero was measured.
