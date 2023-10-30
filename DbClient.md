`DbClient` is an abstract class implementing some methods common to all database clients.

# Properties
| Name | Type | Description
| ------ | -- | -- | 
| `count` | Number | The number of times `call` was invoked

# Methods
## `call (q, p, options)`
This synchronous method creates and returns a new [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall) instance for the query `q` with parameters `p` and given `options` where `q` is:
* either a SQL string with placeholders for all parameters from the Array `p`;
* or a [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery) instance — in which case `p` is ignored.
No actual request is sent to the database, the `DbCall` created is left to be manipulated.

## `do (sql, params, options)`
This asynchronous method executes the `sql` satement with the `params` list and returns the corresponding [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall) instance. This method invokes `call` with `maxRows` option forcibly set to `0` (to communicate that no result set is expected) and awaits for it to `exec ()`.

## `getStream (q, p, options)`
This asynchronous method executes 
* either the given SQL string `q` with the given `p`[arameters] list
* or the given [DbQuery](DbQuery) `q` (in which case `p` is ingnored)

and returns the corresponding result set a [Readable](https://nodejs.org/dist/latest/docs/api/stream.html#class-streamreadable) stream. 

Internally invokes `call` with `maxRows` option forcibly set to `Infinity` (to communicate that the stream result is expected) and awaits for it to `exec ()`.

The `DbCall` instance is available as the special `[Symbol.for ('call')]` property of the stream returned. 

## `createMigrationPlan ()`
This synchronous method creates a new [DbMigrationPlan](DbMigrationPlan) instance bound to this database connection.
```js
const plan = this.db.createMigrationPlan ()
```
