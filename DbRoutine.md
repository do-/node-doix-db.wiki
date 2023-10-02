`DbRoutine` is a [DbObject](DbObject) descendant describing a stored piece of executable code.

This class is considered abstract, instances must be [DbProcedure](DbProcedure)s, [DbFunction](DbFunction)s or, maybe, some vendor specific objects.

# Properties
| Name | Type | Description | Notes
| ------| -- |-- |- |
|`model`|[DbModel](DbModel)|The model this view belongs to.|
| `name`| `String` | logical name of this view in the containing [DbSchemaSource](DbSchemaSource)| May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.| Unquoted
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`. | Unquoted
| `qName`| `String` | Qualified name | quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `lang` | `String` | The programming language name | Such as `'SQL'`
| `parameters` | [[DbRoutineParameter](DbRoutineParameter)] | Parameter list | `[]` by default
| `body` | `String` | The source code | In `lang`
| `options` | [`String`] | Miscellaneous options | Vendor specific,  `[]` by default
