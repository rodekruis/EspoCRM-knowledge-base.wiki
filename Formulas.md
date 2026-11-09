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

JSON registration file:
- Formula.json

#### Median Related Base
```
<?php

// Folder-based namespace: this must match where the file lives
// (custom/Espo/Custom/Classes/FormulaFunctions/).
namespace Espo\Custom\Classes\FormulaFunctions;

use Espo\Core\Formula\ArgumentList;
use Espo\Core\Formula\Functions\BaseFunction;
use Espo\Core\Di;

/**
 * Shared logic for the two median functions.
 *
 * It is abstract, so it can't be called from Formula directly. The two
 * small subclasses (MedianRelated and MedianRelatedEmptyAsZero) only decide
 * how empty values are handled, and everything else happens here.
 *
 * Formula usage: ext\medianRelated(LINK, FIELD)
 *   LINK  = relationship name on the parent entity, e.g. 'koboSubmissions'
 *   FIELD = name of the field on the related records to take the median of
 */
abstract class MedianRelatedBase extends BaseFunction implements Di\EntityManagerAware
{
    // Gives this class access to $this->entityManager for database queries.
    use Di\EntityManagerSetter;

    /**
     * Implemented by each subclass.
     * true  = empty values count as 0
     * false = empty values are left out of the calculation
     */
    abstract protected function emptyAsZero(): bool;

    /**
     * Runs when the function is called in a formula.
     * $args holds the arguments written in the formula, in order.
     */
    public function process(ArgumentList $args)
    {
        // Both arguments (link and field) are required.
        if (count($args) < 2) {
            $this->throwTooFewArguments(2);
        }

        // Evaluate the arguments to plain values, e.g. 'koboSubmissions'
        // and 'peopleReached'. They are evaluated rather than read as raw
        // text, so variables such as $field also work as arguments.
        $link = $this->evaluate($args[0]);
        $field = $this->evaluate($args[1]);

        // The record the formula is running on (the parent entity).
        $entity = $this->getEntity();

        // Build a query for the parent's related records, selecting only
        // the one field we need to keep the query light.
        $query = $this->entityManager
            ->getRDBRepository($entity->getEntityType())
            ->getRelation($entity, $link)
            ->select([$field]);

        // In 'exclude' mode, filter out records where the field is empty
        // (NULL) at database level. In 'zero' mode no filter is added,
        // so those records stay in the result.
        if (!$this->emptyAsZero()) {
            $query->where([$field . '!=' => null]);
        }

        // Collect the values into a plain PHP list of numbers.
        // In 'zero' mode, NULL or '' becomes 0.0; otherwise the value is
        // cast to a float.
        $values = [];
        foreach ($query->find() as $related) {
            $value = $related->get($field);
            $values[] = $value === null || $value === '' ? 0.0 : (float) $value;
        }

        // No values at all: return null so the target field stays empty.
        $n = count($values);
        if ($n === 0) {
            return null;
        }

        // Sort ascending, then find the middle position.
        sort($values);
        $mid = intdiv($n, 2);

        // Odd count: the median is the middle value.
        //   (n=5 -> mid=2 -> third value)
        // Even count: the median is the average of the two middle values.
        //   (n=4 -> mid=2 -> average of the 2nd and 3rd values)
        // n=1 returns that value, and n=2 returns the average of both.
        return $n % 2 === 1
            ? $values[$mid]
            : ($values[$mid - 1] + $values[$mid]) / 2;
    }
}
```

#### Median Related
```
<?php

namespace Espo\Custom\Classes\FormulaFunctions;

class MedianRelated extends MedianRelatedBase
{
    protected function emptyAsZero(): bool
    {
        return false;
    }
}
```

#### Median Related Empty As Zero
```
<?php

namespace Espo\Custom\Classes\FormulaFunctions;

class MedianRelatedEmptyAsZero extends MedianRelatedBase
{
    protected function emptyAsZero(): bool
    {
        return true;
    }
}
```

#### formula.json
```
{
    "functionClassNameMap": {
        "ext\\medianRelated": "Espo\\Custom\\Classes\\FormulaFunctions\\MedianRelated",
        "ext\\medianRelatedEmptyAsZero": "Espo\\Custom\\Classes\\FormulaFunctions\\MedianRelatedEmptyAsZero"
    }
}
```