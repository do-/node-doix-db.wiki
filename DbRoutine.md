`DbRoutine` is a [DbObject](DbObject) descendant describing a stored piece of executable code.

This class is considered abstract, instances must be [DbProcedure](DbProcedure)s, [DbFunction](DbFunction)s or, maybe, some vendor specific objects.

# Properties
See [DbObject's Properties](DbObject#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |- |
| `lang` | `String` | The programming language name | Such as `'SQL'`
| `parameters` | [[DbRoutineParameter](DbRoutineParameter)] | Parameter list | `[]` by default
| `body` | `String` | The source code | In `lang`
| `options` | [`String`] | Miscellaneous options | Vendor specific,  `[]` by default
