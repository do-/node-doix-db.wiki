`DbCall` is a class representing a single call to a database.

# Properties
| Name | Type | Default | Description
| ------ | -- | -- | -- |
| `db` | [DbClient](DbClient) |  | The client this call belongs to
| `sql` | String |  | The SQL source of the statement to execute
| `params` | Array | `[]` | List of parameters for this call
| `result` | any |  | The driver dependent internal result of the call
| `error` | Error |  | The error occurred during the call 
| `columns` | [{name, type}] | result column definitions
| `rows` | see [below](#maxRows) |  | The records fetched
| `maxRows` | Number | `0` | Maximal number of records to be fetched
| `rowMode` | see [below](#rowMode) | `undefined` | Expected record format

## maxRows
| Value | `rows` type | Description
| ------ | -- | -- |
| `0` | `undefined` | No records are fetched (e. g. for DML, DDL statements)
| finite positive | Array | 
| `Infinity` | [stream.Readable](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamreadable) | 

## rowMode
| Name | Description
| ------ | -- |
| `undefined` | No result is expected to be returned
| `'scalar'` | Records as scalars (only 1st field is fetched, others are discarded)
| `'array'` | Records as Arrays
| `'object'` | Records as Objects (field names are property names)
