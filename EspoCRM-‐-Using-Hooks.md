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

