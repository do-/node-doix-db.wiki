`DbView` is [DbRelation](DbRelation) descendant describing a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)).

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name`| `String` | name of this view in the database and in the containing [DbObjectMap](DbObjectMap)
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key. 

For a SQL view, `pk` has to physical sense, but still worth declaring as a logical metadata, e. g. for the view to be used as a [DbReference](DbReference) target.

# Constructor
```js
new DbView ({columns, pk})
```