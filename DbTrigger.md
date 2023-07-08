`DbTrigger` is an object describing a [DbTable](DbTable)'s trigger.

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this table belongs to.
| `name`| `String` | logical name of this table in the containing [DbObjectMap](DbObjectMap). May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName`| `String` | fully qualified and quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
