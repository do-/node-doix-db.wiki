`DbSchema` is named [DbObject](DbObject) collection representing a single schema of a database.

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this schema belongs to.
|`name`| `String` | logical name of this schema in the containing [DbModel](DbModel). `null` for the default schema.
|`schemaName`| `String` | physical name of this database schema, unquoted. Must be unique inside a given `model`
|`prefix`| `String` | quoted `schemaName` with `.` appended after, or an empty string if it's undefined
|`map` | [Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map) | Collection of [DbObject](DbObject)s of the schema described
|`src`|[DbSchemaSource](DbSchemaSource)|Where to find source files to load

# Events
| Name | Description |
| ---- | ----------  |
`'object-created'` | Emitted for each object created during [`add ()`](#add).

# Methods
## add
This synchronous method takes a string `name` and the arbitrary object `options`, sets `name` therein, calls `lang.getDbObjectClass (options)` and writes to `this.map` the new instance of that class having passed the same argument to the constructor, with `schema`, `model` and `lang` fields injected. Emits `'object-created'`. If `this.map` already has `name` set, throws an error.