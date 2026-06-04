You can find documentation and step-by-step guide on how to customize EspoCRM.

* [Extension Creation](#extensions)
* [Make custom entities and fields "non-deletable"](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#make-custom-entities-and-fields-non-deletable)
* [Calculate fields continuously without flowcharts](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#calculate-fields-continuously-without-flowcharts)
* [Duplicate checking for custom fields](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/duplication/dupecheck.md)
* [Create global filters for all users](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/globalFilters/globalFilter.md)
* [Field validation with regex](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/fieldValidation/fieldValidation.md)
* [Export and import flowcharts, workflows and reports](#export-and-import-flowcharts-workflows-and-reports)
* [Fields Dynamic Logic](#fields-dynamic-logic)
* [Data retention flowcharts](#data-retention-flowcharts)
* [Using hooks](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#using-hooks)
* [User interface and layout manager](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#user-interface-and-layout-manager)
* [Translations](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#translations)
* [Remove Custom Prefix](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#remove-custom-prefix)
* [Cascading Select with Automatic Filters](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#cascading-select-with-automatic-filters)
* [Setting the GET API limit](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#setting-the-get-api-limit)
* [Deactivate users who haven't logged in](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#deactivate-users-who-havent-logged-in)


# Extensions
## Introduction
Extensions for EspoCRM can be considered as pre-made templates that you can deploy very fast. This extension can include entities, fields, layouts, formulas and other settings related to entities. This also allows you to quickly copy over a (custom) data model from one instance (e.g. dev) to another EspoCRM instance (e.g. production). The company behind EspoCRM uses [extensions ](https://www.espocrm.com/extensions/)for their offering of paid extra functionality. 

## Structure
The file structure of the extension package:

1. manifest.json – a file that contains extension properties such as name and version;
2. files/ – a directory that contains extension files;
3. scripts/ – a directory that contains extension scripts. (optional)

`NOTE: Extension Name can be configured in the manifest.json`
There is more detailed information on the specifics in this [repository](https://github.com/rodekruis/DEH-EspoCRM-Deployment/blob/main/create-espo-extension-and-entity-using-extension.md#2-entity-specifics)

## Creating an extension
Prerequisite: a file manager that can handle SSH, for this purpose, [WinSCP ](https://winscp.net/eng/index.php)is recommended, but [PuTTY ](https://www.putty.org/)can most probably also be used

Steps:
1. Open WinSCP (right the VM (remote), left is your local machine) & login with VM credentials.
    - Host name is the IP address
    - Port number is 22
    - If cannot access: check if VM is accessible from your IP address (Azure -> network -> set SSH IP address to your own). 
2. In /var/www/espocrm/data/espocrm/ find the custom folder. Here all the custom entities + layouts + formulas + labels are stored. 
3. Copy the whole custom folder to your local computer (drag and drop in WinSCP)
4. Structure of the "custom" folder: a "manifest.json" file and a "files" folder. 
5. Now on your local computer
	1. Create a new folder called "files" and copy the entire "custom" folder in "files". (Don't use the "client" folder if that exists).
	2. Create a template manifest file (copy-paste the deh "manifest.json") and place it on the same folder level next to the "files" folder
	3. Zip the "files" folder and the "manifest.json" 
Upload the .zip to your new EspoCRM as an extension. 

More extensive documentation can be found [here](https://github.com/rodekruis/DEH-EspoCRM-Deployment). Note: the more extensive docs should be moved to this knowledge base in the future. 

## Extension deployment
There are two ways you can deploy an extension onto your EspoCRM: manual deployment via the UI of EspoCRM or via the command line in the Virtual Machine. The easier and preferred way is to deploy it manually via the UI.

### 1. Manual Deployment

Open your espo CRM, as an Admin, and navigate to the extensions page. Click on choose file and select the ZIP

![upload extension](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/110089322/f4134c0c-7e14-4ea4-a1f4-9a749f272b38)


Once the Zip is selected click upload and you'll get this pop-up.

![installation](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/110089322/ba442e5f-4f7d-426f-a479-4f933bc7acc7)

Click on Install and that should apply the changes to your espo.

### 2. Via the command line in the Virtual Machine.

Connect to the server where you are hosting EspoCRM via SSH, and navigate to:

`/var/www/espocrm/data/espocrm$`

If you list out the files in this directory, you should see the command.php file. This is what we can use to deploy the extension.

```bash
php command.php extension --file="path/to/extension/package.zip"
```

It's important to note, the path to the extension can be a local ZIP  on the computer your're connecting to the VM from.

# Make custom entities and fields "non-deletable"

- to make an Entity non-deletable set `"isCustom": false` in 
`custom/Espo/Custom/Resources/metadata/scopes/<MyEntity>.json`
- to make a Field non-deletable set `"isCustom": false` under `fields/<MyField>` in
`custom/Espo/Custom/Resources/metadata/entityDefs/<MyEntity>.json`

# Calculate fields continuously without flowcharts
If a field can be calculated with [EspoCRM-compatible SQL expressions](https://docs.espocrm.com/user-guide/complex-expressions/), you can configure it so that it will be calculated "at runtime", i.e. each time it is visualized in any layout, automatically. For example, to calculate `age` from `dateofBirth` in the entity `cPersonAffected`, edit the `age` field in `.../Custom/Resources/metadata/entityDefs/cPersonAffected.json` as 
```
"age": {
            "type": "int",
            "notStorable": true,
            "readOnly": true,
            "isCustom": true,
            "select": "YEAR(NOW()) - YEAR(cPersonAffected.dateof_birth) - IF(MONTH(NOW()) < MONTH(cPersonAffected.dateof_birth) OR (MONTH(NOW()) = MONTH(cPersonAffected.dateof_birth) AND DAY(NOW()) < DAY(cPersonAffected.dateof_birth)), 1, 0)"
        },
```

# Duplicate checking for custom fields
See [here](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/duplication/dupecheck.md)

# Create global filters for all users
See [here](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/globalFilters/globalFilter.md)

# Field validation with regex
See [here](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/fieldValidation/fieldValidation.md)

# Export and import flowcharts, workflows and reports

There is an easy way to quickly grab the existing flowcharts, workflow or reports (these are part of the [Advanced Pack](https://www.espocrm.com/extensions/advanced-pack/)) from one instance and paste it to another instance. This can save a lot of time of manually creating and bug solving. Prerequisite is that the imported new flowchart/workflow/report uses fields of entities which are already available in the receiving instance.

## Export
1. Go to the overview of whatever you want to copy (Flowcharts, Workflows via Administration; Reports is an entity so go the the List layout of this entity as a regular user)
2. Select what you want to copy
3. In the 'Actions' button, click 'Export'
4. Select CSV as Format and export all fields
5. Save it with a descriptive name

## Import
1. Go to the Import module (Administration -> Data/Import)
2. 'Entity Type': select what you want to import (note: flowcharts are called here Process Flowcharts)
3. Upload your CSV
4. Under 'What to do?', select 'Create Only'
5. Click 'Next' and then 'Run Import'
6. Confirm if the import status is Complete

## Importing Dashboard Templates
By default, [Dashboard Templates](https://docs.espocrm.com/administration/dashboards/#dashboard-templates) are not possible to select within the Import module. Import can be enabled by changing the following file: 
1. Go to scopes/DashboardTemplate.json
2. Add `"importable": true` (don't forget a comma if this is part of multiple lines)
3. Save modifications and rebuild

# Fields Dynamic Logic

Dynamic Logic parameters are available for every field (Administration) > Entity Manager > Fields 

The Dynamic Logic allows to define conditions making certain fields visible, required or read-only. Conditions will be checked automatically when data in the form is changed.

For Enum, Array, Multi-Enum, Checklist fields it's possible to define different sets of options that will be available for the field depending on which condition is met. Note, that the order of option list is taken into account.

Dynamic logic can control:

Visibility − if the field is visible or not;
Required − if the field is required or not;
Read-only − if the field read-only or not;
Options − conditions that determine which options are available (for Enum, Array, Multi-Enum, Checklist fields);
Invalidity − conditions making the field invalid 

Conditions are configured through user interface, no coding required.

![Screenshot (519)](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/109222295/6bd3b120-2dbe-4f15-83fc-2feb0450367e)
![Screenshot (520)](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/109222295/3a1d577f-a38c-43a9-b85e-d2f59b3832dd)

## Conditional Options

Here are some scripts to efficiently set up advanced conditional options.

### Cascading Enum Fields
Add conditional options to an enum field (`targetfield`) based on the values of another enum field (`conditionalfield`).

Example: if `conditionalfield` has values X and Y, then `targetfield` can only have values X and Y.

See [addEnumConditionalField.py](https://github.com/rodekruis/EspoCRM-knowledge-base/tree/main/customization/conditionalOptions#addenumconditionalfieldpy)

### Custom Cascading Select
Under constructions, see [CascadingSelect.py](https://github.com/rodekruis/EspoCRM-knowledge-base/tree/main/customization/conditionalOptions#cascadingselectpy)

# Data retention flowcharts
It is best practice to remove unused data periodicallly. This is to avoid doing harm with unnecessary storing personal data and to make sure the database is kept clean. 

Removing data can be done in multiple methods:
1. With Flowcharts and Reports. This requires to purchase the EspoCRM Advanced Pack
2. With a cron job on the VM that queries the database on specific conditions for deletion and then sets deleted = true
3. With a central service (logic app or web app / API) that goes through all registered EspoCRM instances and deletes certain unused data.

Only the first method (flowcharts and reports) is currently implemented.

## Removing data with flowcharts and reports
This solution requires the Advanced Package from EspoCRM and at least one report and one flowchart. For DEH, the following [data retention flowchart and report](https://github.com/rodekruis/EspoCRM-knowledge-base/tree/main/customization/dataRetention) have been made. This template will only work if there are Cases (specific entity from DEH) in your instance. If you have another entity that you want to remove records from, you can adjust these templates accordingly. The templates can be imported via the Import module in EspoCRM UI.

# Using hooks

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

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/d2abd1c6-42d7-42e3-9631-6686639a2a4e))


_3. Clear cache:_

* After creating the hook, clear the EspoCRM cache to ensure that the changes take effect.

This example demonstrates how an Entity Hook can be used to automatically update a custom field in the 'Account' entity whenever a 'Contact' record is created or updated. The 'LastContactUpdate' field in the 'Account' entity will be updated with the current timestamp whenever a related 'Contact' is modified, providing a way to track the last update from associated contacts for each record.


### **Metadata hooks:**

In EspoCRM, a metadata hook is a customization mechanism that allows you to modify and extend the metadata of the CRM application. Metadata encompasses the structural elements of the CRM, such as entities, fields, layouts, and relationships. A metadata hook provides a way to alter these components without directly modifying the core codebase.

**Here's a simple example:**

Imagine you want to add a new custom field to an entity in EspoCRM, such as adding a "Priority" field to the "Cases" entity. Instead of manually modifying the entity definition in the CRM's administration panel, you can use a metadata hook to achieve this programmatically.

In a metadata hook, you define a PHP class with methods corresponding to specific events, such as "beforeSaveEntity" or "afterMetadataLoaded." These methods allow you to interact with and modify the metadata of EspoCRM at different points in its execution.

See code example below:

![image](https://github.com/rodekruis/EspoCRM-knowledge-base/assets/62642010/58b757f9-6e3c-4eb0-9e51-fc685477f0ce)


In this example, the afterMetadataLoaded method is triggered after the metadata is loaded. It checks if the 'Cases' entity exists and then adds a new custom field named 'priority' to the 'Cases' entity.

By using metadata hooks, we can dynamically adjust the structure of EspoCRM to suit our needs without directly modifying core files, making it easier to manage customizations and updates.

# User interface and layout manager
EspoCRM’s Layout Manager allows you to customize how the user interface is displayed and organized. While the main layout is usually kept fixed for user friendliness, you can still make targeted changes without disrupting the overall design. This is especially useful for posting temporary messages, such as system maintenance alerts, directly to active users. By placing the message in the interface, only those currently using the system will see it, avoiding unnecessary emails or other communication channels. What it looks like (purple box):

<img width="500" height="250" alt="image" src="https://github.com/user-attachments/assets/b856c493-7ec7-42ca-a4b9-f80935aa7446" />

## How to do it?

1. Open the Layout Manager (or a layout set) and select the detail view.
2. Click the pencil icon to edit.

<img width="656" height="191" alt="image" src="https://github.com/user-attachments/assets/022d31d1-f498-4fe7-9744-1fcfe101347f" />

3. Add the text for your notification.
4. Save your changes.
<img width="656" height="260" alt="image" src="https://github.com/user-attachments/assets/294728ee-5ed1-4a8d-875d-c7ac4faa51c6" />

Another way of communicating with users directly through the interface is by adding a Memo to the home dashboard, to create for example a 'Welcome' message:

<img width="600" height="150" alt="image" src="https://github.com/user-attachments/assets/462987aa-2cca-4571-bd1f-dce00331b1ce" />


**Tip**: You can add a **tooltip** (info icon) to any field to provide additional information about it. This is another very easy way to make the layout more user-friendly. To add one, go to Entity Manager > *Entity Name* > Fields > *Field Name*, then enter your text in the 'tooltip text'.

<img width="200" height="100" alt="image" src="https://github.com/user-attachments/assets/c0f6a989-be82-4d41-a0d0-83f9dc1ac358" />

# Translations

Translations in EspoCRM can be done by changing the labels in the [Label Manager](https://www.espocrm.com/tips/label-manager/). Since this can be a lot of work to translate manually, there is a [special script](https://github.com/rodekruis/espo-translate) to translate everything automatically. One can choose whether to translate only custom entities or the whole application. After automatic translation, one should still check the quality of the translations in the Label Manager and potentially add or edit translations. The preferred language can be selected by users by clicking on the three dots in the top-right of the screen and then selecting Language.

**Bug fix: translate headers in the list view**

In some cases the headings in the list-view are not translated even though the translations are correctly filled in the label manager. A solution has been found for this item by editing the EspoCRM backend:
- Go to `/var/www/espocrm/data/espocrm/custom/Espo/Custom/Resources/layouts`.
- For each entity, go into its folder and delete `list.json`; this will enable the translations provided in the i18n folders to be used instead.
- Repeat for `listSmall.json`.

**Run translation script locally**
1. Clone repo locally
2. Start docker
3. Add the URL + keys of the translator to the script
4. Open your terminal
5. In the terminal, use commands provided in the readme
6. In the terminal, build docker image with ``docker build .``
7. Check image id with ``docker image ls``
8. Run docker image with ``docker run -p 8000:8000 [imageID]``
9. After run was done, open browser with localhost port 8000 (port was specified before) http://[localhost](http://localhost:8000/):8000/ 
10. Use the API
11. If you like to see what docker containers are running use ``docker ps -a``, also use this to check for the name
12. If you like to stop the docker container that is running use ``docker stop [name]``
13. If you like to remove the docker container, make sure it stopped running and use ``docker rm [name]``
14. If you like to remove the image use ``docker image rm [imageID]``

# Remove custom prefix
A newly set up EspoCRM instance by default will add a 'C' for every new entity and field that you manually add via the admin UI. By automatically appending a prefix to custom fields, links, and entity types, EspoCRM aims to mitigate potential conflicts that may arise with future extensions or functionality updates. While this change serves a purpose, it may not align with every user’s preferences or requirements. 

To remove the custom prefix, the following steps are needed:
1. Log in via SSH to the VM
2. Navigate to application/Espo/Resources/defaults/config.php
3. Open config.php (you can use sudo nano)
4. Change 'customPrefixDisabled' => false, to 'customPrefixDisabled' => true,
5. Rebuild EspoCRM, do a hard reset and confirm it works

# Cascading Select with Automatic Filters

### Problem and Context

In humanitarian projects, we often need users to select information from long lists in a specific hierarchical order, for example:
1. First, select **Region** (admin level 1)
2. Then, select **Province** (admin level 2) from the list of provinces that belong to the previously-selected region
3. Then, select **Municipality** (admin level 3) from the list of municipalities that belong to the previously-selected province

In other words, we want to prevent the user from selecting e.g. the province from the full list of provinces, as the list can be long and the user can erroneously select a province that doesn't belong to the previously-selected region. This is usually called _[cascading select](https://support.kobotoolbox.org/cascading_select.html)_ or _dependent dropdowns_. Another example would be the [CEA Feedback coding framework](https://communityengagementhub.org/resource/feedback-coding-framework-template/), divided in Type (level1), Category (level2) and Code (level3).

In EspoCRM terms, this translates into the following user flow:
1. User is creating or editing an entity which has three fields: Region, Province, and Municipality.
2. User clicks Region and select one.
3. User clicks Province: only Provinces related to the selected Region are shown.
4. User selects a Province.
5. User clicks Municipality: only Municipalities related to the selected Province are shown.
6. User selects a Municipality.

Bottom line: The user only sees relevant options and no long lists.

### How to implement this

> [!NOTE]
> In the following, we call `MainEntity` the entity which contains the cascading select fields; if there is more than one, repeat the following steps for each entity.

1. Create three entities, for example, `Level1`, `Level2`, and `Level3`.
2. Set up relationships, for example:
      * Link `Level2` many-to-one with `Level1`
      * Link `Level3` many-to-one with `Level2`

      * Link `MainEntity` with `Level1`, `Level2`, `Level3` (**choose one** of the two patterns below):
        - **Single selection (many-to-one):**
          * Link `MainEntity` many-to-one with `Level1`
          * Link `MainEntity` many-to-one with `Level2`
          * Link `MainEntity` many-to-one with `Level3`

        - **Multiple selection (many-to-many):**
          * Link `MainEntity` many-to-many with `Level1`, and tick **Link Multiple Field**
          * Link `MainEntity` many-to-many with `Level2`, and tick **Link Multiple Field**
          * Link `MainEntity` many-to-many with `Level3`, and tick **Link Multiple Field**
   
> [!WARNING]
> In the following, we assume that the relationships use a consistent naming schema, i.e. that the names of the links are consistent. For example, if `MainEntity` relates to `Level1` through a link named `level1`, then the name of the link between `Level2` and `Level1` is also `level1`. Similarly, if `MainEntity` relates to `Level2` through a link named `level2`, then the name of the link between `Level2` and `Level1` is also `level1`, etc. If each relationship has a link with a different name, _repent and turn to God, so that your sins may be wiped out, that times of refreshing may come from the Lord._ [Acts 3:19].

3. Set up the layouts for each entity, with the cascading select fields visible
4. Create [custom selectHandlers](https://docs.espocrm.com/development/metadata/client-defs/#selecthandler):
      * First handler: between `Level1` and `Level2`
      * Second handler: between `Level2` and `Level3`
      * [OPTIONAL] Third handler: between `Level1` and `Level3`, but not necessary since users (usually) first select the second level before selecting the third level. If users select the first level first and the third level after, this third handler could be useful.

So handlers go here:
`/var/www/espocrm/data/espocrm/client/custom/src/handlers/select-related/<handler-name>.js`

> If the folders don't exist, create the folders inside `client/custom/`

> [!NOTE]
> Placeholder meaning:
> - `<link-to-levelX>` = Link name on `MainEntity` (e.g. `regions`, `cercleses`)
> - `<levelY-link-to-levelX>` = Link name on the child entity (`LevelY`) pointing to its parent (`LevelX`) (e.g. `region` on `Level2`, `cercles` on `Level3`)
> - `<relationship-type-suffix>` = suffix added to the handler filename according to the relationship type between `MainEntity` and the parent level used for filtering:
>   * `MtoO` if `MainEntity.<link-to-levelX>` is many-to-one 
>   * `MtoM` if `MainEntity.<link-to-levelX>` is many-to-many

First handler: `/var/www/espocrm/data/espocrm/client/custom/src/handlers/select-related/<level2-by-level1><relationship-type-suffix>.js`
Example: 
- `district-by-province-MtoO.js` 
- `district-by-province-MtoM.js`

> Two variants depending on `MainEntity` relationship type to `Level1`:
>   * **Variant A — MtoO** If `MainEntity.<link-to-level1>` is many-to-one → use `...Id` and filter `is`
>   * **Variant B — MtoM** If `MainEntity.<link-to-level1>` is many-to-many → use `...Ids` and filter `in`

**Variant A — MtoO**
```
define(['handlers/select-related'], Dep => {
    return class extends Dep {

        getFilters(model) {
            const advanced = {};

            let parentId = null;
            let parentName  = null;
            
            console.log('getFilters called for <level2-by-level1>');

            if (model.get('<link-to-level1>Id')) {
                parentId = model.get('<link-to-level1>Id');
                parentName = model.get('<link-to-level1>Name');
            } else {
                console.log('No <link-to-level1>Id found on model');
            }

            if (parentId) {
                advanced.<level2-link-to-level1>Id = {
                    attribute: '<level2-link-to-level1>Id',
                    type: 'equals',
                    value: parentId,
                    data: {
                        type: 'is',
                        nameValue: parentName,
                    },
                };
            } else {
                console.log('No <link-to-level1>Id, advanced filter not set');
            }

            return Promise.resolve({
                advanced: advanced,
            });
        }
    }
});
```
**Variant B — MtoM**
```
define(['handlers/select-related'], Dep => {
    return class extends Dep {

        getFilters(model) {
            const advanced = {};

            console.log('getFilters called for <level2-by-level1>');

            // MainEntity.<link-to-level1> is Link-Multiple => <link-to-level1>Ids (array)
            const parentIds = model.get('<link-to-level1>Ids') || [];

            if (parentIds.length) {
                // Level2.<level2-link-to-level1> is Link (many-to-one) => <level2-link-to-level1>Id
                advanced.<level2-link-to-level1>Id = {
                    attribute: '<level2-link-to-level1>Id',
                    type: 'in',
                    value: parentIds
                };
            } else {
                console.log('No <link-to-level1>Ids found on model');
            }

            return Promise.resolve({
                advanced: advanced,
            });
        }
    }
});
```

Second handler: `/var/www/espocrm/data/espocrm/client/custom/src/handlers/select-related/<level3-by-level2><relationship-type-suffix>.js`

> Two variants depending on `MainEntity` relationship type to `Level2`:
>   * **Variant A — MtoO** If `MainEntity.<link-to-level2>` is many-to-one → use `...Id` and filter `is`
>   * **Variant B — MtoM** If `MainEntity.<link-to-level2>` is many-to-many → use `...Ids` and filter `in`
**Variant A — MtoO**
```
define(['handlers/select-related'], Dep => {
    return class extends Dep {

        getFilters(model) {
            const advanced = {};

            let parentId = null;
            let parentName  = null;
            
            console.log('getFilters called for <level3-by-level2>');

            if (model.get('<link-to-level2>Id')) {
                parentId = model.get('<link-to-level2>Id');
                parentName = model.get('<link-to-level2>Name');
            } else {
                console.log('No <link-to-level2>Id found on model');
            }

            if (parentId) {
                advanced.<level3-link-to-level2>Id = {
                    attribute: '<level3-link-to-level2>Id',
                    type: 'equals',
                    value: parentId,
                    data: {
                        type: 'is',
                        nameValue: parentName,
                    },
                };
            } else {
                console.log('No <link-to-level2>Id, advanced filter not set');
            }

            return Promise.resolve({
                advanced: advanced,
            });
        }
    }
});
```
**Variant B — MtoM**
```
define(['handlers/select-related'], Dep => {
    return class extends Dep {

        getFilters(model) {
            const advanced = {};

            console.log('getFilters called for <level3-by-level2>');

            // MainEntity.<link-to-level2> is Link-Multiple => <link-to-level2>Ids (array)
            const parentIds = model.get('<link-to-level2>Ids') || [];

            if (parentIds.length) {
                // Level3.<level3-link-to-level2> is Link (many-to-one) => <level3-link-to-level2>Id
                advanced.<level3-link-to-level2>Id = {
                    attribute: '<level3-link-to-level2>Id',
                    type: 'in',
                    value: parentIds
                };
            } else {
                console.log('No <link-to-level2>Ids found on model');
            }

            return Promise.resolve({
                advanced: advanced,
            });
        }
    }
});

```

5. Adjust the client of the `MainEntity`: `/var/www/espocrm/data/espocrm/custom/Espo/Custom/Resources/metadata/clientDefs/<MainEntity>.json`
> Replace <link-to-levelX> keys below with the actual relationshipPanels keys.
> Replace each handler name with the correct variant suffix: `MtoO` or `MtoM`, depending on the relationship type between `MainEntity` and the parent level.
```
...
    "relationshipPanels": {
        "<link-to-level1>": {
            "layout": null,
            "selectPrimaryFilterName": null
        },
        "<link-to-level2>": {
            "layout": null,
            "selectPrimaryFilterName": null,
            "selectHandler": "custom:handlers/select-related/<level2-by-level1><relationship-type-suffix>",
            "createHandler": "custom:handlers/select-related/<level2-by-level1><relationship-type-suffix>"
        },
        "<link-to-level3>": {
            "layout": null,
            "selectPrimaryFilterName": null,
            "selectHandler": "custom:handlers/select-related/<level3-by-level2><relationship-type-suffix>",
            "createHandler": "custom:handlers/select-related/<level3-by-level2><relationship-type-suffix>"
        }
    }
...
```
6. Rebuild backend and clear cache (it's a button in the Admin menu).

# Setting the GET api limit
The default api limit is 200 records, and the api does not support pagination. This is changend in the config.php file.

Go to your home espo folder (for dockerised installations its `/var/www/espocrm/data/espocrm`)

Go to the `config` filder

Then: `sudo nano config.php` (or any other type of editor)

Find `recordListMaxSizeLimit` and change the number to the desired numer

Close and save.

# Deactivate users who haven't logged in

**Goal:** automatically set Users who have not logged in for _x_ days to `isActive = false`.

EspoCRM’s built‑in **“Last Access”** value is UI‑only and cannot be used for automation.  
To safely deactivate inactive users, we implemented a **custom Scheduled Job** that:

- derives **last successful login** timestamps from the **Auth Log**
- stores them in a **custom User field** (recommended: `cLastLoginAt`)
- enables **reports, workflows, and policy enforcement**
- avoids hooks, core changes, and UI‑based heuristics

This approach is **secure, deterministic, upgrade‑safe, and lightweight**.

## Background / Problem

EspoCRM displays a *Last Access* timestamp on the User profile, but:

- it is **not stored as a normal database field**
- it reflects **activity**, not authentication
- it is **not accessible** to:
  - reports
  - formulas
  - workflows
  - scheduled automations
  - jobs

For **security‑relevant decisions** (e.g. disabling unused accounts), using UI activity is unreliable and unsafe.

## Solution overview

We implemented **last login tracking** using three layers:

1. **Scheduled Job (technical layer)**
   - Collects authentication facts from the Auth Log
   - Writes them to a real, storable field
2. **List Reports (selection layer)**
   - Identify users who have not logged in for _x_ period of time
3. **Scheduled Workflows (policy layer)**
   - Enforce deactivation and/or notifications

## Implementation details

### 1. Create the custom User field
In EspoCRM UI:

1. Go to Administration → Entity Manager → User
2. Add a new field:
   * Name: cLastLoginAt
   * Type: DateTime
   * Label: Last login at
3. Save
4. Add to layout (optional)

Purpose:
This field stores the last successful authentication timestamp per user.
Users who never logged in will remain NULL.

### 2. Create job registration

Make sure you are at the root path: /var/www/espocrm/data/espocrm

Create metadata directory structure if it does not exist
```
sudo mkdir -p custom/Espo/Custom/Resources/metadata/app
```

Create scheduledJobs.json with the job registration
```
sudo tee custom/Espo/Custom/Resources/metadata/app/scheduledJobs.json > /dev/null <<'EOF'
{
  "SyncUserLastLoginAt": {
    "jobClassName": "Espo\\Custom\\Jobs\\SyncUserLastLoginAt"
  }
}
EOF
```

Fix ownership and permissions
```
sudo chown -R www-data:www-data custom/Espo/Custom/Resources
sudo chmod 0755 custom/Espo/Custom/Resources
sudo chmod 0644 custom/Espo/Custom/Resources/metadata/app/scheduledJobs.json
```

### 3. Create the Scheduled Job PHP file

Create the Jobs directory if it does not exist
```
sudo mkdir -p custom/Espo/Custom/Jobs
```

Create the job PHP file with the full implementation
```
sudo tee custom/Espo/Custom/Jobs/SyncUserLastLoginAt.php > /dev/null <<'EOF'
<?php

namespace Espo\Custom\Jobs;

use Espo\Core\Job\JobDataLess;

class SyncUserLastLoginAt implements JobDataLess
{
    public function run(): void
    {
        // Load internal configuration (contains DB credentials)
        $config = include 'data/config-internal.php';
        $db = $config['database'];

        $dsn = sprintf(
            'mysql:host=%s;port=%d;dbname=%s;charset=%s',
            $db['host'],
            $db['port'] ?? 3306,
            $db['dbname'],
            $db['charset'] ?? 'utf8mb4'
        );

        $options = [
            \PDO::ATTR_ERRMODE            => \PDO::ERRMODE_EXCEPTION,
            \PDO::ATTR_DEFAULT_FETCH_MODE => \PDO::FETCH_ASSOC,
        ];

        // Enforce TLS when database requires secure transport
        if (!empty($db['sslCA'])) {
            $options[\PDO::MYSQL_ATTR_SSL_CA] = $db['sslCA'];
            $options[\PDO::MYSQL_ATTR_SSL_VERIFY_SERVER_CERT] = true;
        }

        $pdo = new \PDO($dsn, $db['user'], $db['password'], $options);

        // Determine last successful login per user from auth logs
        $rows = $pdo->query("
            SELECT username, MAX(created_at) AS last_login
            FROM auth_log_record
            WHERE username IS NOT NULL AND username <> ''
            GROUP BY username
        ")->fetchAll();

        if (!$rows) {
            return;
        }

        // Update stored last login field on User entity
        $update = $pdo->prepare("
            UPDATE user
            SET c_last_login_at = :lastLogin
            WHERE user_name = :username
        ");

        foreach ($rows as $row) {
            $update->execute([
                ':lastLogin' => $row['last_login'],
                ':username'  => $row['username'],
            ]);
        }
    }
}
EOF
```

The job must:
* load DB config from data/config-internal.php
* connect via TLS (required when require_secure_transport=ON)
* discover the Auth Log table dynamically
* compute MAX(login_timestamp) per username
* update user.c_last_login_at

### 4. Apply Changes

After adding or modifying job files:
```
php clear_cache.php
php rebuild.php
```

Optional manual test: 
```
sudo docker exec -it espocrm bash -c "cd /var/www/html && php clear_cache.php && php rebuild.php && php bin/command run-job SyncUserLastLoginAt"
```
Note that the above can be different if the database is not containerized.

Create a Scheduled Job via the EspoCRM Admin UI:
Administration -> Scheduled Jobs -> + Create Scheduled Job -> Select SyncUserLastLoginAt and schedule it accordingly (e.g. weekly at a certain time at night).

### 5. Create List Report of Users not having logged in for x period of time

Create a List Report on the User entity with filters:
* isActive = true
* cLastLoginAt < now − X days
* (optional) exclude system, admin, or API users

This report defines who should be affected, but does not take action yet.

### 6. Create Flowchart on User entity using the List Report to automatically deactivate and/or notify them

Create a Workflow or BPM Flowchart:
* Entity: User
* Source: the List Report created above
* Actions:
    * set isActive = false
    * optionally send notification(s)

Important:
The Scheduled Job only prepares data.
All policy decisions belong in workflows/flowcharts.

