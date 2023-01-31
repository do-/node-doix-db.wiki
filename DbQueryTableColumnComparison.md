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


 
