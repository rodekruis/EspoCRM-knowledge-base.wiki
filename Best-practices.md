If you do espoCRM configuration, try to stick to these best practices:

* Naming conventions
    * for names of entities, fields, options: alsways use lowerCamelCase without `_`
    * when having multiple fields (or entities) in the same category put that in the start of the field/entity name, e.g. `financeIncome`, `financeRent`, etc.
    * naming ENTITIES: singular
    * naming LABELS: all first letter capital
    * Naming convention workflow/flowchart: PROGRAM_COUNTRY_name (lowerCamelCase)
    * Naming convention records: (related)entity - UUID or (related)entity - datetime(now)
    * Avoid naming ENTITIES as following to avoid possible conflicts: `Match`
* Stick to either 1, 2 or 4 column layouts for detailed views
* Never use integer fields for phone numbers, as the have a [technical maximum](https://learn.microsoft.com/en*us/cpp/cpp/integer*limits?view=msvc*170) of 2147483647
* For regular expression *> varchar (also phone number)
* Users should never share email addresses
* Add comment (incl. reason if necessary), inital and date to lines in formula/workflow
* Add description with explanation to flowchart / workflow about intended use
* Not use default contact entity but create new one for more flexibility / has too prominent role in espo
* Do not create many-to-many for assigned users, instead use follow
* All fields should be audited (change history)
* Be critical regarding data resposibility: reflect on the wishes of the users, not necessary to implement right away
* Hide irrelevant information for normal usars. E.g. rejected / not approved people for callcenter agents
* Remove fields that you end up not using yourself (eg. testing)
* Do not write whole questions in labels
* Normally, use varchar not text field (only if really long/need newlines)
* For calculated fields, only show if populated
* Always use flowcharts, do not use workflow (for overview reasons, flowcharts can do everything a workflow can)
* Do not share credentials to admin account, rather make multiple admin accounts
* For fields with personal data, tick the personal data button. This makes it easier to define roles, especially for api users (e.g. PowerBI user)