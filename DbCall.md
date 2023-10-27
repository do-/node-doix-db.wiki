`DbCall` is a class representing a single call to a database.

# Properties
| Name | Type | Description
| ------ | -- | -- |
| `db` | [DbClient](DbClient) | The client this call belongs to
| `sql` | String | The SQL source of the statement to execute
| `params` | Array | List of parameters for this call, empty (zero length, not null) by default