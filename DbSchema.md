`DbSchema` is a named [DbObject](DbObject) collection representing a single [schema](https://github.com/ronsavage/SQL/blob/master/sql-2016.ebnf#L5083) of a database.

Besides being a container, `DbSchema` acts as the objects factory: each [DbObject](DbObject) instance should appear as a result of its [create](#create) method, normally, in the course of [add](#add)'ing it to the registry, e. g. when [load](DbSchemaSource#load)ing it from source files.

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
| Name | Description | Note
| ---- | ----------  | - |
`'object-created'` | Emitted for each object [`create`](#create)d in the context of this schema | But not necessarily made its part
`'object-added'` | Emitted for each object actually [`add`](#add)ed to the model | 

# Methods
## `add`
### Parameters

| Name | Type | Description |
| ---- | ---- |----|
| `name` | `String` | The name of the [DbObject](DbObject) instance to create
| `options` | `Object` | The bag of options to pass to the constructor

### Description

This synchronous method:
* sets `options.name` to `name`;
* creates a new [DbObject](DbObject) instance of with `create (options)`;
* stores the object into `this.map` using `name` as the key.
* emits the `'object-added'` event with the instance as the payload;

## `create`
This synchronous method:
* takes the bag of `options.name`;
* calls  `lang.getDbObjectClass (options)`;
* creates a new instance of the resulting class with `options` passed as a parameter;
* injects `schema`, `model` and `lang` fields therein;
* calls [setLang](DbObject#setLang) for the object created (which triggers vendor dependent adjustments);
* emits the `'object-created'` event with the instance as the payload;
* returns the object created.