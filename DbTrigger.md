`DbTrigger` is an object describing a [DbTable](DbTable)'s trigger.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name`| `String` | logical name of this trigger. Normally, generated.
| `qName`| `String` | quoted name of the trigger safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
