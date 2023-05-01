This [DbClient](DbClient)'s asynchronous method executes the given `sql` with the given `params` list and returns the limited portion of the resulting record set as an [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array).

In the default implementation, the actual work is done by the abstract `getStream` method to be implemented for each DBMS driver separately. As there is no chance to pass the regular `null` value through the object stream, the special value `Symbol.for ('NULL')` is supported to represent null values with `rowMode: 'scalar'`. `getArrayBySql` translates it to `null`.

Though  `getArrayBySql` may be totally independent from `getStream`, which is the case for [doix-db-postgresql](https://github.com/do-/node-doix-db-postgresql/wiki/getArrayBySql).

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

# Options
| Name | Type | Description
| ---- | ---- | ---------- |
| `maxRows` | `Number` | The maximum rows to be physically fetched, 1000 by default. 
| `rowMode` | `undefined`, `'array'` or `'scalar'` | See [below](#rowMode)
| `isPartial` | `Boolean` | If `true`, the (sql, params) result may be effectively larger than `maxRows`: only portion of it will be fetched. By default (and for any `isPartial` value but `true`), large result set will cause an Error. This option is reserved for internal use.

## `rowMode`
| Value | Description
| ---- | ---------- |
 `undefined`| Default mode: each record is represented by a plain [Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
 `'array'`  | Records as [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)s of field values
 `'scalar'` | For each record, only the first (and, normally, the only) field value is fetched, e. g. `getArray ('SELECT id FROM users')` returns an array of IDs.

# Returned Array Extra Properties

The returned [Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) value has some non-standard, [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) named properties

| Name |Type| Description
| ---- | -- |-------- |
|`Symbol.for('columns')`|[{name, type}]| result column definitions