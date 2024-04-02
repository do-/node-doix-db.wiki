`DbView` is a [DbRelation](DbRelation) descendant describing a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)).

As for all [DbObject](DbObject)'s descendants, instances of this class should only be created by calling `DbSchema`'s [create](DbSchema#create) method (normally, in the course of [add](DbSchema#add)ing).
# Properties
See [DbObject's Properties](DbObject#Properties)

See [DbRelation's Properties](DbRelation#Properties)

| Name | Type | Description | Notes
| ------| -- |-- |- |
| `sql` | `String` | The SQL query source | Part of `CREATE VIEW` after `AS`. May end with `WITH CHECK OPTION` etc.
| `wrap` | `Boolean` | If `true`, the raw `sql` is replaced with `SELECT ${columns} FROM (${sql})` | Ensures the column list consistency when `SELECT *` is in use, but may impact performance, so `false` by default
| `specification` | `String` | Part of `CREATE VIEW` between the view name and `AS` | May contain a custom column list (unrelated to `columns`) and some vendor specific options
| `options` | `String` |  SQL code to place between `CREATE` and `VIEW` | `RECURSIVE` and so on.

# Sample description
```js
// module.exports = 
{

    label: 'Some view',

    columns: {
        id: 'int    // PK',
    },
    
    pk: 'id',

  /* CREATE */

//  options: 'RECURSIVE',

  /* VIEW ${name} */

//  specification: '(id)',

  /* AS */

    sql: 'SELECT 1 AS id' // + ' WITH CHECK OPTION'

}
```