Welcome to the EspoCRM knowledge base wiki! This wiki is meant to gather all the knowledge, documentation and best practices around the usage of EspoCRM by humanitarians. The general documentation on EspoCRM can be found [here](https://docs.espocrm.com/). On this page, you'll find answers to frequently asked questions.

## What is a CRM?
**CRM** stands for _Customer Relationship Management_, and it can refer to a technology, a process or a strategy. Usually, a CRM is used for business, however, with a growing need of data management, more and more humanitarian organisations are establishing their own CRM. 

## What is EspoCRM?
EspoCRM is just one of the available Open Source CRM software. It allows you to manage registrations, transactions, and all information needed in CVA programs.

## Why EspoCRM?
There are many reasons why 510 has chosen Espo over other CRM systems, below are just a few reasons
* Open Source
* Active, large, supportive community
* It is constantly updated and maintained, being used by 50k+ companies
* Highly customizable
* Allows for front-end customization (meaning that you do not need an IT background to customize the system to your needs)
* Successfully used by multiple NS for sectorial and/or multi-purpose cash programs
* Relatively low costs (that are related to hosting and maintenance rather than the system itself)
* Generally, it is free to use, expect for a few advanced functionalities

## EspoCRM functionalities
| Functionality                                                     | Example                                                             |
| ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| Create/edit/delete entities, from the UI or other systems         | Register PA with Kobo and automatically create an entity in EspoCRM |
| Link entities with one another                                    | Automatically link payments to a unique PA                          |
| Role-based access control                                         | Only CVA Co. validates inclusions of PAs                            |
| Integration with financial data management systems / FSPs\*       | Execute payments through 121 or RedRose                             |
| Send emails to beneficiaries                                      | Notify PA of delay in next payment with email                       |
| Integration with programmable communication tools (e.g. Twilio)\* | Collect feedback from PA with WhatsApp, Viber, Facebook, etc.       |
| Automate processes with flowcharts or workflows\*                 | Automatically send a message to PA if a payment fails               |

\* needs the EspoCRM advanced pack

## Which skills do I need to use EspoCRM?
Different skills are needed depending on your role.
* Normal **users** can expect to learn necessary functionalities in 1-2 days of training, or can learn by themselves if digitally savvy (see: [User Guide](https://docs.espocrm.com/#user-guide)).
* **Admins**, i.e. people customizing and maintaining EspoCRM, can expect to learn necessary functionalities in 1 week of training.

Admins will need to be equipped with increasingly advanced skills depending on the level of support that they are expected to provide.

### Level 1 support
* **Typical tasks**: invite users, reset passwords, help users navigate the UI, explain how EspoCRM is (not) meant to be used, update a field.
* **Skills needed**: familiarity with EspoCRM [Users](https://docs.espocrm.com/administration/users-management/), [Roles](https://docs.espocrm.com/administration/roles-management/), [Authentication](https://docs.espocrm.com/administration/2fa/), and the general [User Guide](https://docs.espocrm.com/#user-guide).
* **Typical job description**: anyone digitally literate who is familiar with the system (e.g. program officer, branch manager, helpdesk employee).

### Level 2 support
* **Typical tasks**: add a new field, create a new entity, relate two entities with one another, automate a task (flowcharts, workflows).
* **Skills needed**: familiarity with EspoCRM [Entity Manager](https://docs.espocrm.com/administration/entity-manager/), [Fields](https://docs.espocrm.com/administration/fields/), [Layouts](https://docs.espocrm.com/administration/layout-manager/), [Dynamic Logic](https://docs.espocrm.com/administration/dynamic-logic/), and [Formula script](https://docs.espocrm.com/administration/formula/).
* **Typical job description**: IM officer/coordinator, IT support specialist.

### Level 3 support
* **Typical tasks**: setup the server on which EspoCRM is hosted, install/update EspoCRM, create/restore a backup, update network settings.


Depending on how EspoCRM is hosted
* [**Azure Linux VM**](https://learn.microsoft.com/en-us/azure/virtual-machines/overview) (recommended):
  * **Skills needed**: familiarity with [Azure and cloud concepts](https://learn.microsoft.com/en-us/collections/n6ga8m0jkgrwk), [Azure VM](https://learn.microsoft.com/en-us/training/modules/intro-to-azure-virtual-machines/), [manage backups](https://learn.microsoft.com/en-us/training/modules/protect-virtual-machines-with-azure-backup/), [monitor VM health](https://learn.microsoft.com/en-us/training/modules/monitor-azure-vm-using-diagnostic-data/), [configure VM network](https://learn.microsoft.com/en-us/training/modules/configure-network-for-azure-virtual-machines/), basic [bash scripting](https://www.geeksforgeeks.org/bash-scripting-introduction-to-bash-and-bash-scripting/) for installing/updating EspoCRM, basic [server configuration](https://docs.espocrm.com/administration/server-configuration/) in case of issues, and basic [DNS concepts](https://en.wikipedia.org/wiki/Domain_Name_System).
  * **Typical job description**: cloud administrator, cloud engineer, IT specialist with cloud experience.
* [**Web hosting service**](https://en.wikipedia.org/wiki/Web_hosting_service) with [Softaculous](https://www.softaculous.com/) or equivalent:
  * **Skills needed**: familiarity with the web hosting control panel ([cPanel](https://docs.cpanel.net/) or equivalent), through which backups and updates are managed, and basic understanding of [DNS concepts](https://en.wikipedia.org/wiki/Domain_Name_System). [Softaculous](https://www.softaculous.com/) takes care of installing EspoCRM.
  * **Typical job description**: web administrator / webmaster, IT specialist.
* [**EspoCloud**](https://www.espocrm.com/cloud/):
  * **Skills needed**: none, EspoCRM provides level 3 support. Basic IT knowledge will facilitate the discussions with the EspoCRM support team, but is not needed per se.
  * **Typical job description**: anyone digitally literate.

## How much does EspoCRM cost?

* If hosted on Azure: 68 - 142 CHF per year of infrastructure (servers, database, etc.) 
* If hosted on a web hosting service or EspoCloud: the cost of that service
* Advanced package: 185 CHF per year with Red Cross Red Crescent discount
* Third-party integrations: none (excluding the third-party costs, e.g. SMS, transactions…)
* Trainings: 1 week for admins, 2 days for users

Comparison with other products
* Zendesk: 633 - 1,280 CHF _per user per year_
* Salesforce: 287 - 3,793 CHF _per user per year_
* MS Dynamics: 575 - 17,243 CHF _per user per year_

### Azure Non-profit subscription
- What is the Azure non-profit subscription?​
  - Microsoft provides grants and discounts for eligible nonprofit organizations, including cloud services like Microsoft 365, Azure and Power Platform, Surface hardware, on-premises software, and digital skilling.
  - The non-profit subscription offers $2,000 (USD) free credits per year. These credits can be used for the Azure IT infrastructure, which will normally mean that the VM does not cost any actual money, as it is not more than $2000.
  - More information: [Technology and software grants and discounts for nonprofits | Microsoft Nonprofits](https://www.microsoft.com/en-us/nonprofits/offers-for-nonprofits)
> Annual Azure Grant
Leverage $2,000 (USD) Azure services credits per year and access the complete portfolio of Azure products and cloud services. Sign up for the Nonprofit Azure Onboarding Concierge and Success Center to set up your credits.
- Who is eligible for the Azure non-profit subscription? 
  - Eligibility is country specific. From our experience every RCRC organization is eligible for the non-profit subscription. ​
  - For more information: [Nonprofits Grants & Credits Eligibility | Microsoft Nonprofits](https://www.microsoft.com/en-us/nonprofits/eligibility)
- How to apply for the Azure non-profit subscription​?
  - Go to: [Nonprofit offers](https://nonprofit.microsoft.com/en-us/getting-started)
  - Press "Apply"
    - _The non-profit subscription can be added to the Microsoft 365 account (where the NS manages their email addresses). We can also continue and merge it later by contacting Microsoft, but not preferred due to the extra time and effort it takes)_
  - Follow the steps
  - Wait for approval​
    - It can take a few business days for Microsoft to validate your organization. ​
  - Once it is accepted, you can sign in to the [Nonprofit hub](https://nonprofit.microsoft.com/en-us/getting-started) to manage your account.


<!--## EspoCRM interface
### Entities
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/81edc258-bc5d-4733-8c40-5e4e18cadb1d)

### Fields/Properties of entities
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/38fc65f1-e7f4-4c4b-afea-e5c48efb7fc9)
### Settings and configurations
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/9d5221c3-910d-4c7c-b3a3-4d756746d16b)
### User settings
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/151fb417-65b3-4104-b8bc-23f71232a44b)
### Data modelling
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/606b6922-aa64-4201-86b9-2c555ff9f8ba)

## Data modelling

### What is data modelling?

* Data modeling is the process of **defining** and **representing** an **information system**, and how its parts connect with each other.
* The goal is to **clarify** and **standardize** what **data** we collect, how we store it and what we can do with it.
* Data can be modeled at various levels of abstraction, from high-level to very detailed.
* Guiding principles, in order of importance:
* Operational / legal requirements:
1. Logical consistency
2. Simplicity

### Why data modelling?

* Easier to **explain** how the system works and hand it over to NS / colleague
* Easier to **integrate** with other systems, because requirements are specified
* Nudges your programmatic counterpart (e.g. CVA Co.) to take decisions and define processes
* By defining the data model upfront, easier to **avoid bottlenecks**, redundancies and inefficiencies later in the process. (F.e. Inconsistencies in how data is collected among NS branches, Manual copy-paste of data from one format to the other, Impossible to integrate with FSP because of missing data)

### Data modelling process

1. Identify the entities, i.e. the main objects of your information system
* Person Affected
* Payment
* Feedback message

2. Identify properties of each entity
* Person Affected - Full name: text, Age: number, etc
* Payment - Amount: number, Execution date: date, etc
* Feedback message - Text: text, Phone number: number, etc
![image](assets/images/entity_properties.png)

3. Identify relationships among entities
![image](assets/images/entity_relationships.png)

4. Identify relationships among properties of entities
![image](assets/images/entity_properties_relationships.png)

### Relationships

| Cardinality          | When to use it                                             | Example                         |
| -------------------- | ---------------------------------------------------------- | ------------------------------- |
| Many to one (\*:1)   | Multiple instances of A are related to one instance of B   | A: payment, B: person affected  |
| One to one (1:1)     | Unique instances of A are related to unique inst. of B     | A: host family, B: host house   |
| One to many (1:\*)   | One instance of A is related to multiple instances of B    | A: branch, B: volunteer         |
| Many to many (\*:\*) | Multiple instances of A are related to multiple inst. of B | A: activity, B: person affected |
-->
