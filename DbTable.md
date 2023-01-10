`DbTable` is [DbRelation](DbRelation) descendant describing a regular relational database table.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions
| `pk` | [`String`] | the list of column names composing the primary key

# Constructor
This class is considered abstract, so the constructor
```js
new DbRelation ({columns, pk})
```