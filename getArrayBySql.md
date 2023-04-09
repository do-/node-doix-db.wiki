This [DbClient](DbClient)'s asynchronous method executes the given `sql` with the given `params` list and returns the limited portion of the resulting record set as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

In the default implementation, the actual work is done by the abstract `getStream` method to be implemented for each DBMS driver separately. Though  `getArrayBySql` may be totally independent from `getStream`, which is the case for [doix-db-postgresql](https://github.com/do-/node-doix-db-postgresql).

From the application developer's perspective, `getArrayBySql` is a limited version of [getArray](getArray) used internally in its implementation.

```js
  const COLUMNS = Symbol.for ('columns')
  const {db} = this

  const records = await db.getArrayBySql (
    'SELECT * FROM in_data WHERE status = ?'
    , [100] 
//  , {
//  }
  )
```