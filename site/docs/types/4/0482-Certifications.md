<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->

# 0482 Certifications

Many regulations and industry bodies define certifications that can confirm a level of support, capability or competence in an aspect of a digital organization's operation. Having certifications may be necessary to operating legally or may be a business advantage.

The description of a particular type of certification is described using a [*CertificationType*](/types/4/0440-Organizational-Controls) entity.

The certifications awarded can be captured in the metadata repository to enable both use and management of the certification process.  

![UML](0482-Certifications.svg)

## Certification relationship

An element that meets the requests laid out in a certification type is said to be "certified".  This is represented by the *Certification* relationship. This relationship is a *multi-link* relationship so multiple certifications, with different conditions, can be defined at one time.  It is a subtype of [*StampedRelationship*](/types/0/0010-Base-Model), so it can carry a label and description, and a fingerprint and/or hash of the certificate.

* *label* - display label to use when the relationship is drawn in a graph.
* *description* - description of the relationship in free-text.
* *fingerprint* - A string value that represents the content that this relationship represents.
* *fingerprintAlgorithm* - The algorithm used to generate the fingerprint (when present).
* *hash* - A long value that represents the content that this relationship represents.
* *hashAlgorithm* - The algorithm used to generate the hash (when present).
* *certificateId* - Unique identifier of the actual certificate.
* *coverageStart* - Start date for the certification/license.
* *coverageEnd* - End date for the certification/license.
* *conditions* - Any special conditions or endorsements over the basic certification/license type.
* *certifiedBy* - Person or organization awarding the certification.
* *certifiedByTypeName* - Type of element referenced in the certifiedBy property.
* *certifiedByPropertyName* - Name of the property from the element used to identify the certifiedBy property.
* *custodian* - The person, engine or organization that will ensure the certification/license is honored.
* *custodianTypeName* - Type of element referenced in the custodian property.
* *custodianPropertyName* - Name of the property from the element used to identify the custodian property.
* *recipient* - The person or organization that received the certification.
* *recipientTypeName* - Type of element referenced in the recipient property.
* *recipientPropertyName* - Name of the property from the element used to identify the recipient property.
* *notes* - Notes on why decision were made relating to this element, and other useful information.

## RegulationCertificationType relationship

A [*CertificationType*](/types/4/0440-Organizational-Controls) that comes from a regulation can be linked to the [element describing the Regulation](/types/4/0405-Governance-Drivers) using the *RegulationCertificationType* relationship type.

## Statements of applicability

Some certifications, such as ISO/IEC 27001, are awarded against a standard that contains a reference set of controls.  The organization's record of which of those controls apply to it, why, and how far each one has been implemented is a *statement of applicability*.  It is described in [0423 Security Definitions](/types/4/0423-Security-Definitions#statements-of-applicability) and is linked to the certification type it supports with the [*GovernedBy*](/types/4/0401-Governance-Definitions) relationship.

--8<-- "snippets/abbr.md"