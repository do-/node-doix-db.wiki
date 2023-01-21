`DbView` is [DbRelation](DbRelation) descendant describing a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)).

# Properties
| Name | Type | Description
| ------| -- |-- |
|`model`|[DbModel](DbModel)|The model this view belongs to.
| `name`| `String` | logical name of this object in the containing [DbObjectMap](DbObjectMap). May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName`| `String` | fully qualified and quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key. 

For a SQL view, `pk` has to physical sense, but still worth declaring as a logical metadata, e. g. for the view to be used as a [DbReference](DbReference) target.

# Constructor
```js
new DbView ({columns, pk})
```