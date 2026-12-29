<!-- SPDX-License-Identifier: CC-BY-4.0 -->
<!-- Copyright Contributors to the ODPi Egeria project. -->


# Governance Domain

A *Governance domain* is a focus area for governance that needs collaboration across the organization and so cannot be handed to a single team.

???+ info "Examples of governance domains"
    ![Governance Domain Examples](/guides/planning/governance-program/governance-domain-examples.svg)
    
    Governance domains can vary in scope and importance to the business.  In the example above, *Corporate Governance* ensures that the business operates legally. It is the key focus of the board or directors and includes financial reporting.

    At the heart of the organization's operation are three governance domains that are often run separately, but in fact are highly dependent on one another:

    * *Data (or Information) Governance* focuses on the appropriate use and management of data.
    * *Information Security (InfoSec)* focuses on the security of the IT Systems (and sometimes the physical security of buildings and plant).
    * *IT Infrastructure* ensures systems are correctly set up and managed.so they deliver the level of service required by the business.  This governance domain often uses a taylored version of IT Infrastructure Library (ITIL).

    Software development needs governance to ensure it is properly designed, built and tested - and fit of purpose.  This governance is typically guided by a software development method, such as *Agile Development* and covers all aspects of the software development lifecycle.

    There are other domains that are more specialized.  For example:

    * *Privacy* focusses on compliance with data subject privacy.  It interacts with the data governance, software development lifecycle and IT Infrastrcuture domains.
    * *Human Capital Management* combines Human Resources (HR) and the management team of the organization to ensure the people they employ receive the training and support to build the right skills to support the business.
    * *Risk Management* assesses and, where necessary mittigates against the risks that may impact the organization.  It is often lead by the finance team because the level of risk can affect their credit rating.  However in some industries, such as banking, where the reporting and management of risk is covered by specific regulations, there is a separate organization that interfaces with the regulators.
    * *Physical Asset Management* manages the physical buildings, furnature, machinery, computers etc that the organization owns.  It is responsible for maintenance and replacement of these items.
    * *Product Assurance* ensures the products that the organization sells meet regulatory requirements and match the ethos of the organization.
    * *Procurement* focussed on the policies and rules assicuated with the products and services bought by people across the organization.  There may be a seprate procurement team that interacts with suppliers to ensure bulk discounts and quality.  They would work with other leaders in the organization to ensure the approach matches the needs of the business.
    * *Sustainability* is a relatively new governance domain that focuses on the effective use of resources to improve long-term sustainability of the organization's operations.


## Multi-faceted Governance

Each domain is typically the responsibility of a different executive in the organization.  Different domains may use slightly different terminology and often run different tools, but in fact they are very similar in the way that they operate.  Egeria allows the teams from the different governance domains to collaborate and benefit from each other's efforts.
We call this collaboration **Multi-faceted Governance** ([more detail](/practices/coco-pharmaceuticals/scenarios/defining-multi-faceted-governance/overview)).



## Activity within a Governance Domain

A governance domain may be driving a transformation strategy, planning support for a regulation, driving an efficiency campaign or developing an assurance program for your organization.

The work associated with the domain typically includes some attention to people, process, data and technology.

* *People* may require new skills and need to embrace new/additional roles and responsibilities.  These additional tasks need to be balanced with existing workloads, and may mean that other work is delayed or abandoned.
* *Processes* may need to be defined to help people coordinate their work across the organization.
* *Data* may need to be collected to report to regulators or determine the effectiveness of the governance activities.
* *Technology* may need to be deployed to support automation, communication and new capabilities.


These changes typically result in new [projects](/concepts/project) being spawned to deliver certain changes.  They can be organized under a single campaign, with nested projects and tasks used to organize the work and track progress.

A governance domain typically has a [community](/concepts/community) that is used to bring people together for education, status updates, celebrations and to provide a forum for discussion and new ideas.

## Governance Domain Definitions

Governance domains are represented by *[valid metadata values](/guides/planning/valid-values/overview)* that are referenced by the *domainIdentifier* property.  This is an integer and by convention "0" means "applies to all domains".

![Governance Domain Descriptions](/guides/planning/governance-program/governance-domain-definitions.svg)
> The governance domain descriptions organized in a valid value set under the `domainIdentifier` attribute

The governance domain descriptions include the *preferredValue* for the  *domainIdentifier* property, a *displayName* and a *description*.  The *domainIdentifier* property is an integer and by convention "0" means "applies to all domains".
The *displayName* is a short name for the domain and is used in the UI to display the domain.
The *description* is a longer description of the domain.

The [Core Content Pack](/content-packs/core-content-pack/overview) adds the following governance domain definitions:


| Domain Identifier | Display Name                   | Description                                                                                                                                                                                                                                      |
|:------------------|:-------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 0                 | All                            | Governance program leadership and shared definitions.                                                                                                                                                                                            |
| 1                 | Data                           | The governance of data and its use.                                                                                                                                                                                                              |
| 2                 | Privacy                        | The support for data privacy.                                                                                                                                                                                                                    |
| 3                 | Information Security (InfoSec) | The governance that ensures IT systems and the data they hold are secure.                                                                                                                                                                        |
| 4                 | IT Infrastructure              | The governance of the configuration and management of IT infrastructure and the software that runs on it.                                                                                                                                        |
| 5                 | Software Development Lifecycle | The governance of the software development lifecycle.                                                                                                                                                                                            |
| 6                 | Corporate Governance           | The governance of the organization as a legal entity.                                                                                                                                                                                            |
| 7                 | Asset Management               | The governance of physical assets.                                                                                                                                                                                                               | 
| 8                 | Data Sharing                   | The development and management lifecycle for data sharing mechanism including digital products.                                                                                                                                                  | 
| 9                 | Sustainability                 | Initiatives to improve the operational sustainability of the organization.  This includes sustainability reports to employees and the regulators, along with education for employees and initiatives to reduce the emission of greenhouse gases. | 


Governance domain descriptions can be defined in an [Open Metadata Archive](/concepts/open-metadata-archive) or through the [Valid Metadata API](/services/omvs/valid-metadata/overview).

--8<-- "snippets/abbr.md"
