---
hide:
- toc
---



<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the Egeria project. -->


# Cascade Delete

--8<-- "snippets/features/delete/cascaded-delete-intro.md"

The *cascadedDelete* option also applies when elements are archived or purged:

* An archive follows the same rules as a delete.  If *cascadedDelete* is `true`, the related elements in the table are archived along with the element.  If it is `false`, the archive fails if there are any of these related elements.
* Related elements that have already been [archived](/concepts/memento) (*Memento* classification), or have [not been delivered yet](/concepts/promise) (*Promise* classification), do not cause a delete or an archive to fail if *forLineage* is `false` (the default).  They are left as they are.  For example, a database schema can be archived once all of its tables have been archived.  If *forLineage* is `true`, they are treated like any other related element.
* If *cascadedDelete* is `true`, a purge also purges the related elements in the table.  If it is `false`, only the element itself is purged, and the request does not fail.

If the user is not permitted to delete one of the related elements, the [*strictDelete*](/guides/developer/maintaining-metadata/overview/#elements-that-the-user-is-not-permitted-to-delete) option determines whether the request fails, or leaves that element in place.

--8<-- "snippets/abbr.md"

