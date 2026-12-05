<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

Egeria's build creates the distribution in the `open-metadata-distribution/omag-server-platform/build` directory of `egeria.git`.  There are two versions, and they both contain the same content:

* `distributions` contains the distribution file, `egeria-platform-{release}-distribution.tar.gz`.  This file provides a convenient package to copy Egeria onto a specific machine to run.  See [Installing Egeria](/education/tutorials/building-egeria-tutorial/overview/#installing-egeria) for information on how to unpack this file.
* `unpacked` contains an unpacked copy of the distribution file, useful for running Egeria on the machine where it is built.  It is a directory called `egeria-platform-{release}-distribution.tar.gz`, despite its name.

???+ education "Inside Egeria's Distribution"
    --8<-- "snippets/inside-egerias-distribution-text.md"
