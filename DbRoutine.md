`DbRoutine` is a [DbRelation](DbRelation) descendant describing a stored piece of executable code.

# Properties
| Name | Type | Description | Notes
| ------| -- |-- |- |
|`model`|[DbModel](DbModel)|The model this view belongs to.|
| `name`| `String` | logical name of this view in the containing [DbObjectMap](DbObjectMap)| May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.| Unquoted
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`. | Unquoted
| `qName`| `String` | Qualified name | quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `body` | `String` | The source code | 
