`DbView` is a [DbRelation](DbRelation) descendant describing a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)).

As for all [DbObject](DbObject)'s descendants, instances of this class should only be created by calling `DbSchema`'s [create](DbSchema#create) method (normally, in the course of [add](DbSchema#add)ing).
# Properties
See [DbObject's Properties](DbObject#Properties)

See [DbRelation's Properties](DbRelation#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |- |
| `sql` | `String` | The effective SQL query source | Part of `CREATE VIEW` after `AS`
| `rawSql` | `String` | The original SQL query source | Normally, equals `sql`, but the latter may be adjusted (see `wrap`)
| `wrap` | `Boolean` | If `true`, `rawSql` is replaced with `SELECT ${columns} FROM (${rawSql})` | Ensures the column list consistency when `SELECT *` is in use, but may impact performance, so `false` by default
| `specification` | `String` | Part of `CREATE VIEW` between the view name and `AS` | May contain a custom column list (unrelated to `columns`) and some vendor specific options
| `options` | `String` |  SQL code to place between `CREATE` and `VIEW` | `RECURSIVE` and so on.
| `queue` | `Object` | see [DbQueue](https://github.com/do-/node-doix-db/wiki/DbQueue) |

# Sample description
```js
// module.exports = 
{

    comment: 'Some view',

    columns: {
        id: 'int    // PK',
    },
    
    pk: 'id',

  /* CREATE */

//  options: 'RECURSIVE',

  /* VIEW ${name} */

//  specification: '(id)',

  /* AS */

    sql: 'SELECT 1 AS id' // + ' WITH CHECK OPTION',

    queue: {
        order:      'ts DESC',
        rq:         {type: 'some_notifications', action: 'process'},
//      maxPending: 1,                      // default: no concurrency
//      lag:        [0, 10, 1000, Infinity] // example: slow down on errors, stop on 3rd in a row
//      maxLatency: 10000,                  // execution time limit
//      on:         {start: function () {...this...}, ...}, 
//      globals:    ...,
//      generators: ...,
    },

}
```