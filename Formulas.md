You can find widely used formulas in EspoCRM.
* [Calculate age groups](https://github.com/rodekruis/EspoCRM-knowledge-base/wiki/Formulas#calculate-age-groups)


### Calculate age groups
Given an Integer field `age` and an Enum field `ageGroup`
```
if (age < 5) {
    ageGroup = "0-4";
} else if (age < 18) {
    ageGroup = "5-17";
} else if (age < 60) {
    ageGroup = "18-59";
} else {
    ageGroup = "60+";
};
```

### Calculate age
Given an Integer field `age` and a Date field `dateOfBirth`

`age = datetime\diff(datetime\today(), dateOfBirth, 'years'); `
Also see: [datetime - EspoCRM Documentation](https://docs.espocrm.com/administration/formula/datetime/#datetimediff)


### Set name of record
`name = <fieldname>;`
This name will also show if there is relationships and the related record is shown in the layout.


### Get information from related record
`record\attribute(ENTITY_TYPE, ID, ATTRIBUTE)`

For example get the date of visit for a patient record, where the Patient and Visit entities are related:
`$refField = record\attribute(‘Visit’, visitId, ’dateOfVisit’);`

See: [record - EspoCRM Documentation](https://docs.espocrm.com/administration/formula/record/#recordattribute)

### Set a deadline, taking into account working days and holidays
```
// assign counters
$i = 0;
$date = datetime\format(createdAt, 'Europe/Amsterdam', 'YYYY-MM-DD');

// while there is still days left
while ($i < $deadlineDays) {

    // check if it is a holiday
    $holidayId = record\findOne('CHoliday', 'createdAt', 'desc', 'dateHoliday', $date);

    // check if it is weekend (saturday / sunday) or holiday
    if (datetime\dayOfWeek($date) != 0 && datetime\dayOfWeek($date) != 6 && $holidayId == null) {
        // if not, add working day
        $i = $i + 1;
    };

    // go to next day
    $date = datetime\addDays($date, 1);
};

// check if current deadline day is a holiday
$holidayId = record\findOne('CHoliday', 'createdAt', 'desc', 'dateHoliday', $date);

// while the deadline day is a holiday or weekend
while (datetime\dayOfWeek($date) == 0 || datetime\dayOfWeek($date) == 6 || $holidayId != null) {

    // go to next day
    $date = datetime\addDays($date, 1); 

    // check if current deadline day is holiday
    $holidayId = record\findOne('CHoliday', 'createdAt', 'desc', 'dateHoliday', $date);
};

// set the final day as deadline day
cDeadline = $date;
```

### Calculate medians
EspoCRM does not include a formula to calculate medians out of the box so you will need to include custom formulas in the EspoCRM installation. The following draft formulas were developed using Claude, so please use due diligence when copying them.

Steps to including custom formulas:
1. Access the EspoCRM installation
2. Save the code detailed below in three PHP files and one JSON file in the following locations:
```
<EspoCRM root>/
├── application/
├── client/
├── data/
└── custom/
    └── Espo/
        └── Custom/
            ├── Classes/
            │   └── FormulaFunctions/
            │       ├── MedianRelatedBase.php
            │       ├── MedianRelated.php
            │       └── MedianRelatedEmptyAsZero.php
            └── Resources/
                └── metadata/
                    └── app/
                        └── formula.json
```
If the relevant folders don't already exist, you will have to create them.

3. Log into the EspoCRM web interface as an administrator, navigate to *Administration* and click the *Rebuild* button

#### Code
Formulas included:
- Median Related Base: base median calculation (called upon by the following two formulas)
- Median Related: calculate median in the regular way, ignoring null values
- Median Related Empty as Zero: calculate median, null values are evaluated as 0

