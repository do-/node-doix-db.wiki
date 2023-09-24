`DbObject` is a class describing an element of database schema, such as [DbRelation](DbRelation) ([DbTable](DbTable), [DbView](DbView) etc.) or another entity like stored procedure and so on.

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this object belongs to.
| `name`| `String` | logical name of this object in the containing [DbObjectMap](DbObjectMap). May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName`| `String` | fully qualified and quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `comment`| `String` | Human readable descriptive text to be set via `COMMENT ON` like SQL statements

# Constructor
This class is considered abstract, so the constructor
```js
new DbObject ({name})
```
should never be called explicitly.

In the base implementation, it just:
* checks `name` for being a non empty string,
* splits it into `schemaName` and `localName` and
* copies all properties from the given argument to `this`.

# Methods
## setLang
With the given [DbLang](DbLang) `lang`, calculates all properties specific to this language/dialect.

In the base implementation, sets the `qName` calculated as [`lang.getDbObjectName (this)`](DbLang#getdbobjectname).