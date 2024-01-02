You can find documentation and step-by-step guide on how to customize EspoCRM.

* [Make custom entities and fields "non-deletable"](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#make-custom-entities-and-fields-non-deletable)
* [Duplicate checking for custom fields](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/duplication/dupecheck.md)
* [Create global filters for all users](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/globalFilters/globalFilter.md)
* [Field validation with regex](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/fieldValidation/fieldValidation.md)
* [Export and import flowcharts, workflows and reports](#export-and-import-flowcharts-workflows-and-reports)

# Make custom entities and fields "non-deletable"

- to make an Entity non-deletable set `"isCustom": false` in 
`custom/Espo/Custom/Resources/metadata/scopes/<MyEntity>.json`
- to make a Field non-deletable set `"isCustom": false` under `fields/<MyField>` in
`custom/Espo/Custom/Resources/metadata/entityDefs/<MyEntity>.json`

# Export and import flowcharts, workflows and reports

There is an easy way to quickly grab the existing flowcharts, workflow or reports (these are part of the [Advanced Pack](https://www.espocrm.com/extensions/advanced-pack/)) from one instance and paste it to another instance. This can save a lot of time of manually creating and bug solving. Prerequisite is that the imported new flowchart/workflow/report uses fields of entities which are already available in the receiving instance.

## Exporting existing flowcharts, workflow or reports
1. Go to the overview of whatever you want to copy (Flowcharts, Workflows via Administration; Reports is an entity so go the the List layout as a regular user)
2. Select what you want to copy
3. In the 'Actions' button, click 'Export'
4. Select CSV as Format and export all fields
5. Save it with a descriptive name

## Importing existing flowcharts, workflows or reports
1. Go to the Import module (Administration -> Data/Import)
2. 'Entity Type': select what you want to import (note: flowcharts are called here Process Flowcharts)
3. Upload your CSV
4. Under 'What to do?', select 'Create Only'
5. Click 'Next' and then 'Run Import'
6. Confirm if the import status is Complete

