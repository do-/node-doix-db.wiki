This [DbClient](DbClient)'s asynchronous method executes the given `sql` with the given `params` list (or the given [DbQuery](https://github.com/do-/node-doix-db/wiki/DbQuery)) and returns the value of the first record's first field fetched as a scalar (a Number for a `SELECT COUNT(*)...` query and so on).

```js
  const {db} = this

  const cnt = await db.getScalar (
    'SELECT COUNT (*) FROM users WHERE role = ?'
    , ['employee'] 
//  , {
//    notFound: 0, // Error ('Impossible: SELECT COUNT is never empty')
//  }
  )
```
# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `notFound` | any | This value is returned or thrown if no record were selected at all.
