You can find documentation and step-by-step guide on how to customize EspoCRM.

* [Make custom entities and fields "non-deletable"](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Customization#make-custom-entities-and-fields-non-deletable)
* [Duplicate checking for custom fields](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/duplication/dupecheck.md)
* [Create global filters for all users](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/globalFilters/globalFilter.md)
* [Field validation with regex](https://github.com/rodekruis/EspoCRM-knowledge-base/blob/main/customization/fieldValidation/fieldValidation.md)

# Make custom entities and fields "non-deletable"

- to make an Entity non-deletable set `"isCustom": false` in 
`custom/Espo/Custom/Resources/metadata/scopes/<MyEntity>.json`
- to make a Field non-deletable set `"isCustom": false` under `fields/<MyField>` in
`custom/Espo/Custom/Resources/metadata/entityDefs/<MyEntity>.json`
