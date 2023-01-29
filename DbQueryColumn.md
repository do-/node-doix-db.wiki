`DbQueryColumn` is a class representing a column present in the [DbQuery](DbQuery)'s SELECT, WHERE or ORDER BY clauses.

# Properties
| Name | Type | Description
| ------ | -- | -- |
| `query` | [DbQuery](DbQuery) | The query this column is selected by
| `expr` | String | The expression to be selected (left to the `AS` keyword in the `SELECT` clause)
| `alias` | String | The name of this column in the resulting dataset (right to the `AS` keyword in the `SELECT` clause)
| `qName` | String | Copy of `alias`, safely quoted for interpolation in SQL
| `desc` | Boolean | If `true` and this column is included in the [DbQuery](DbQuery)'s `order` list, the corresponding `expr` in the `ORDER BY` will be followed by the `DESC` keyword.

# Constructor

```js
const myColumn = new DbQueryColumn (myQuery, 'NOW()', 'time_stamp')
```

For [DbRelation](DbRelation) columns described in the [DbModel](DbModel), the [DbColumn.toQueryColumn](DbColumn#toquerycolumn) convenience method is provided.