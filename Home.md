Welcome to the EspoCRM knowledge base wiki! This wiki is meant to gather all the knowledge, documentation and best practices around the usage of EspoCRM by humanitarians. 
The general documentation on EspoCRM can be found [here](https://docs.espocrm.com/).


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

## Why not EspoCRM?
* 
## EspoCRM functionalities
| Functionality                                                     | Example                                                             |
| ----------------------------------------------------------------- | ------------------------------------------------------------------- |
| Create/edit/delete entities, from the UI or other systems         | Register PA with Kobo and automatically create an entity in EspoCRM |
| Link entities with one another                                    | Automatically link payments to a unique PA                          |
| Role-based access control                                         | Only CVA Co. validates inclusions of PAs                            |
| Integration with financial data management systems / FSPs\*       | Execute payments through 121 or RedRose                             |
| Send emails to beneficiaries                                      | Notify PA of delay in next payment with email                       |
| Integration with programmable communication tools (e.g. Twilio)\* | Collect feedback from PA with WhatsApp, Viber, Facebook, etc.       |
| Automate processes with workflows\*                               | Automatically send a message to PA if a payment fails               |

* needs the EspoCRM advanced pack

## EspoCRM Pre Requisites
Add here the document that Olga developed on prerequisites for Espo

## EspoCRM costs

* Infrastructure (servers, database, etc.): 68 - 142 CHF per year
* Advanced package: 276 CHF (one-time only)
* Third-party integrations: none (excluding the third-party costs, e.g. SMS, transactions…)
* Trainings: 1 week for admins, 2 days for users

Comparison with other providers
* Zendesk: 633 - 1,280 CHF _per user per year_
* Salesforce: 287 - 3,793 CHF _per user per year_
* MS Dynamics: 575 - 17,243 CHF _per user per year_


## EspoCRM interface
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

# Data modelling

## What is data modelling?

* Data modeling is the process of **defining** and **representing** an **information system**, and how its parts connect with each other.
* The goal is to **clarify** and **standardize** what **data** we collect, how we store it and what we can do with it.
* Data can be modeled at various levels of abstraction, from high-level to very detailed.
* Guiding principles, in order of importance:
* Operational / legal requirements:
1. Logical consistency
2. Simplicity

## Why data modelling?

* Easier to **explain** how the system works and hand it over to NS / colleague
* Easier to **integrate** with other systems, because requirements are specified
* Nudges your programmatic counterpart (e.g. CVA Co.) to take decisions and define processes
* By defining the data model upfront, easier to **avoid bottlenecks**, redundancies and inefficiencies later in the process. (F.e. Inconsistencies in how data is collected among NS branches, Manual copy-paste of data from one format to the other, Impossible to integrate with FSP because of missing data)

## Data modelling process


1. Identify the entities, i.e. the main objects of your information system
* Person Affected
* Payment
* Feedback message

2. Identify properties of each entity
* Person Affected - Full name: text, Age: number, etc
* Payment - Amount: number, Execution date: date, etc
* Feedback message - Text: text, Phone number: number, etc
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/f7d13824-3187-4398-a17b-9b4164acda7e)


3. Identify relationships among entities
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/1da1ff6b-21b4-4752-b7d5-d3ef1c261514)

4. Identify relationships among properties of entities
![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/1e332d52-40b1-44f2-b101-ab14b3b25339)


## Relationships

| Cardinality          | When to use it                                             | Example                         |
| -------------------- | ---------------------------------------------------------- | ------------------------------- |
| Many to one (\*:1)   | Multiple instances of A are related to one instance of B   | A: payment, B: person affected  |
| One to one (1:1)     | Unique instances of A are related to unique inst. of B     | A: host family, B: host house   |
| One to many (1:\*)   | One instance of A is related to multiple instances of B    | A: branch, B: volunteer         |
| Many to many (\*:\*) | Multiple instances of A are related to multiple inst. of B | A: activity, B: person affected |



## What are hooks?

In EspoCRM, hooks are powerful mechanisms that enable us to inject custom logic and functionalities into the core operations of the CRM platform. Essentially, hooks act as event listeners, allowing us to intercept and modify the system's behaviour before or after specific events occur, such as creating, updating, or deleting records. These customizable entry points provide a way to extend and tailor EspoCRM to meet unique program requirements without directly modifying the core codebase. 

Hooks serve as a bridge between the standard functionality of EspoCRM and the specific needs of a certain project, facilitating seamless integration of custom features, automated processes, and enhanced workflows. Whether it's enforcing data validation, triggering external processes, or implementing complex data validation / de-duplication rules (See IFRC de duplication work with SARC for example), hooks can allow us to adapt EspoCRM to our specific use cases, allowing for a more tailored and efficient EspoCRM experience.

## Types of hooks

There are essentially two types of hooks:

### **Entity hooks:**

Entity Hooks are triggered before or after specific operations on records, such as creation, update, deletion, and retrieval. These hooks serve as predefined entry points for executing custom PHP code before or after these events. We can use this to execute tailored logic, which goes beyond the usual functionality of EspoCRM, by leveraging these hooks we can extend and customise EspoCRM without directly modifying the core codebase. 

Here is an example of a very simple entity hook:

_1. Create a Custom Field:_

First, create a custom field named 'LastContactUpdate' in the 'Account' entity to store the timestamp of the last update from a related 'Contact' record.


_2. Create an Entity Hook:_

* Next, create an Entity Hook to execute custom code when a 'Contact' record is created or updated.

* Create a new PHP file in the custom/Espo/Custom/Resources/metadata/hooks/ directory, for example, AfterContactSave.php.

* Add the following code to the file:

![image](https://github.com/rodekruis/cash-information-management/assets/130642075/cfcc4266-b716-45eb-a99e-e0099b04bbe2)


_3. Clear cache:_

* After creating the hook, clear the EspoCRM cache to ensure that the changes take effect.

This example demonstrates how an Entity Hook can be used to automatically update a custom field in the 'Account' entity whenever a 'Contact' record is created or updated. The 'LastContactUpdate' field in the 'Account' entity will be updated with the current timestamp whenever a related 'Contact' is modified, providing a way to track the last update from associated contacts for each record.


### **Metadata hooks:**

In EspoCRM, a metadata hook is a customization mechanism that allows you to modify and extend the metadata of the CRM application. Metadata encompasses the structural elements of the CRM, such as entities, fields, layouts, and relationships. A metadata hook provides a way to alter these components without directly modifying the core codebase.

**Here's a simple example:**

Imagine you want to add a new custom field to an entity in EspoCRM, such as adding a "Priority" field to the "Cases" entity. Instead of manually modifying the entity definition in the CRM's administration panel, you can use a metadata hook to achieve this programmatically.

In a metadata hook, you define a PHP class with methods corresponding to specific events, such as "beforeSaveEntity" or "afterMetadataLoaded." These methods allow you to interact with and modify the metadata of EspoCRM at different points in its execution.

See code example below:

![image](https://github.com/rodekruis/cash-information-management/assets/130642075/081bb04a-11d8-474e-81ec-fc1c7889b902)


In this example, the afterMetadataLoaded method is triggered after the metadata is loaded. It checks if the 'Cases' entity exists and then adds a new custom field named 'priority' to the 'Cases' entity.

By using metadata hooks, we can dynamically adjust the structure of EspoCRM to suit our needs without directly modifying core files, making it easier to manage customizations and updates.


 
 
