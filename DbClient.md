`DbClient` is an abstract class implementing some methods common to all database clients.
* general purpose
  * [call](https://github.com/do-/node-doix-db/wiki/DbCall)
* data fetching methods
  * [getArray](getArray)
  * [getObject](getObject)
  * [getScalar](getScalar)
* other
  * [createMigrationPlan](createMigrationPlan)

# Properties
| Name | Type | Description
| ------ | -- | -- | 
| `count` | Number | The number of times `call` was invoked

# Methods
## `call (q, p, o)`
This synchronous method creates and returns a new [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall) instance for the query `q` with parameters `p` and options `o` where `q` is:
* either a SQL string with placeholders for all parameters from the Array `p`;
* or a [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery) instance — in which case `p` is ignored.

## `createMigrationPlan ()`
This synchronous method creates a new [DbMigrationPlan](DbMigrationPlan) instance bound to this database connection.
```js
const plan = this.db.createMigrationPlan ()
```
