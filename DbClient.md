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
## `createMigrationPlan ()`
This [DbClient](DbClient)'s synchronous method creates a new [DbMigrationPlan](DbMigrationPlan) instance bound to this database connection.
```js
const plan = this.db.createMigrationPlan ()
```
