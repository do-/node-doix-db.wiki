`DbQueryOr` is a class representing SQL [search condition](https://github.com/ronsavage/SQL/blob/master/sql-92.bnf#L683):

```
<boolean term> [OR <boolean term> OR <boolean term> OR...]
```

# Properties
| Name | Type | Description
| ------ | -- | -- |
| `filters` | Array | list of `{sql, params}` objects, such as [DbQueryTableColumnComparison](DbQueryTableColumnComparison) instances 
| `sql` | String | The SQL fragment to be interpolated in the query: all `filters`' `sql` concatenated with `' OR '`
| `params` | Array | The list of parameters corresponding to all `?` placeholders in `sql`: all `filters`' `params` merged together