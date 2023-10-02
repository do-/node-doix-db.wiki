`DbRelation` is a [DbObject](DbObject) descendant describing a database table like object: a named collection of strictly structured records good to mention in the `FROM` clause of a `SELECT` SQL statement, such as:
* [DbTable](DbTable);
* [DbView](DbView);
and, possibly other similar things.

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this relation belongs to.
| `name`| `String` | logical name of this relation in the containing [DbSchemaSource](DbSchemaSource). May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName`| `String` | fully qualified and quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key
| `keys`| {String: [DbIndex](DbIndex)} Object| index definitions

# Constructor
This class is considered abstract, so the constructor
```js
new DbRelation ({name, columns, pk})
```
should never be called explicitly.

In the base implementation, it:
* copies all properties from the given argument to `this`;
* builds [DbColumn](DbColumn) instances for `columns` from incoming plain Objects or Strings (parsing DSL);
* if `pk` came scalar, wraps it into an Array, empty Array for null or undefined `pk`;
* for each element of `pk`, sets `nullable: false` for the eponymous column, or throws an Error if it's not found.