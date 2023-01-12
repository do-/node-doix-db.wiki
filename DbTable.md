`DbTable` is [DbRelation](DbRelation) descendant describing a regular relational database table.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name`| `String` | name of this table in the database and in the containing [DbObjectMap](DbObjectMap)
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key

# Constructor
```js
new DbTable ({columns, pk})
```