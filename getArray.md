This [DbClient](DbClient)'s asynchronous method executes 
* either the given `sql` with the given `params` list 
* or the given [DbQuery](DbQuery)
and returns the limited portion of the resulting record set as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

The actual work is done by the internal [getArrayOnly](getArrayOnly) method plus [getScalar](https://github.com/do-/node-doix-db/wiki/getScalar) for `COUNT` (if needed).

So `getArray` is a common wrapper method allowing the transparent use of [DbQuery](DbQuery) objects.

```js
  const COLUMNS = Symbol.for ('columns')
  const {db} = this

  const records = await db.getArray (
    'SELECT * FROM in_data WHERE status = ?'
    , [100] 
//  , {
//  ...all options are passed to getArrayBySql
//  }
  )

/* or:
  const records = await db.getArray (
    db.model.createQuery (['in_data', 
      {filters: ['status', '=', 100]}
    ], {order: ['label'], limit: 10, offset: 0})
//  , null // ignored
//  , {
//  ...all options are passed to getArrayBySql
//  }
  )
*/
```
# Options
see [DbCall](https://github.com/do-/node-doix-db/wiki/DbCall)

# Returned Array Extra Properties

The returned [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) value has some non-standard, [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) named properties

| Name |Type| Description
| ---- | -- |-------- |
|`Symbol.for('columns')`|[{name, type}]| result column definitions
|`Symbol.for('query')`|[DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)| copy of the 1st parameter, if it was a DbQuery
|`Symbol.for('count')`|int| The result of [query.toCountingQuery](https://github.com/do-/node-doix-db/wiki/DbQuery#tocountingquery), if the 1st parameter was a DbQuery with `offset` option set.