`DbQueryTableColumnComparison` is a class representing simplest SQL [comparison predicate](https://github.com/ronsavage/SQL/blob/master/sql-92.bnf#L683)s:

```
<table name>.<column name> <comp op> <value>
```

# Properties
| Name | Type | Description
| ------ | -- | -- |
| `table` | [DbTable](DbTable) | The table this predicate is associated to
| `column` | [DbColumn](DbColumn) | The column which value is compared (left side)
| `op` | String | Comparison operator name, uppercase
| `expr` | String | The SQL fragment to be interpolated in the query
| `params` | Array | The list of parameters corresponding to all `?` placeholders in `expr`
 
# Constructor
```js
const myComp = new DbQueryTableColumnComparison (myQueryTable, 'id', 'IN', [1, 2])
```
When created, the new instance adds itself to the `table.filters` list.

## Parameters
| Name | Type | Description
| ------ | -- | -- |
| `table` | [DbTable](DbTable) | The table this predicate is associated to
| `name` | String | `column`'s name.
| `op` | String | Comparison operator name, any case
| `value` | any | The value(s) the `column` is compared to. Missing for unary operators.

# Methods
## setParams
This internal method, called from the constructor, sets `expr` and `params` based on incoming `op` and `value`.