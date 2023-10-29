`DbClient` is an abstract class implementing some methods common to all database clients.
* general purpose
  * [call](https://github.com/do-/node-doix-db/wiki/DbCall)
* data fetching methods
  * [getArray](getArray), [getArrayBySql](getArrayBySql)
    * [getObject](getObject)
      * [getScalar](getScalar)
* other
  * [createMigrationPlan](createMigrationPlan)

# Properties
| Name | Type | Description
| ------ | -- | -- | 
| `count` | Number | The number of times `call` was invoked
