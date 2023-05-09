Each instance of this class or its descendant represent a base data type supported by a DBMS: such as `CHAR`, `DATE` etc.

Storage options (such as VARCHAR's length, DECIMAL precision etc.) are not reflected here: they are properties of individual [DbColumn](DbColumn)s.

# Properties
| Name | Type | Description
| ------| -- |-- |
| `name` | String | The name of the type, good for using in `CREATE TABLE` statement, uppercase.