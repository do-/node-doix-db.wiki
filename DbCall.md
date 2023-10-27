`DbCall` is a class representing a single call to a database.

# Properties
| Name | Type | Default | Description
| ------ | -- | -- | -- |
| `db` | [DbClient](DbClient) |  | The client this call belongs to
| `sql` | String |  | The SQL source of the statement to execute
| `params` | Array | `[]` | List of parameters for this call
| `rowMode` | see [below](#Row-Modes) | `undefined` | Expected record format

## Row Modes
| Name | Description
| ------ | -- |
| `undefined` | No result is expected to be returned
| `'scalar'` | Records as scalars (only 1st field is fetched, others are discarded)
| `'array'` | Records as Arrays
| `'object'` | Records as Objects (field names are property names)
