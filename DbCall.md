`DbCall` is a class representing a single call to a database.

# Options
| Name | Type | Default | Description
| ------ | -- | -- | -- |
| `sql` | String | `''` | The SQL source of the statement to execute
| `params` | Array | `[]` | List of parameters for this call
| `maxRows` | Number | `0` | Maximal number of records to be fetched
| `rowMode` | see [below](#rowMode) | `'object'` | Expected record format

# Properties
| Name | Type | Description
| ------ | -- | -- | 
| `db` | [DbClient](DbClient) | The client this call belongs to
| `rows` | see [below](#maxRows) | The records fetched
| `columns` | [{name, type}] | result column definitions
| `error` | Error | The error occurred during the call 
| `result` | any | The driver dependent internal result of the call

## maxRows
| Value | `rows` type | Description
| ------ | -- | -- |
| `0` | `undefined` | No records are fetched (e. g. for DML, DDL statements)
| finite positive | Array | 
| `Infinity` | [stream.Readable](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamreadable) | object mode, chunks are [records](#rowMode)

## rowMode
| Name | Description
| ------ | -- |
| `'scalar'` | Records as scalars (only 1st field is fetched, others are discarded)
| `'array'` | Records as Arrays
| `'object'` | Records as Objects (field names are property names)
