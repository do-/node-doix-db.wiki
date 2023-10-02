`DbView` is a [DbRelation](DbRelation) descendant describing a [SQL view](https://en.wikipedia.org/wiki/View_(SQL)).

# Properties
| Name | Type | Description | Notes
| ------| -- |-- |- |
|`model`|[DbModel](DbModel)|The model this view belongs to.|
| `name`| `String` | logical name of this view in the containing [DbSchemaSource](DbSchemaSource)| May have the `${schemaName}.${localName}` format.
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.| Unquoted
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`. | Unquoted
| `qName`| `String` | Qualified name | quoted name of the object safe to be interpolated in SQL, DDL etc. Set by a [DbLang](DbLang) descendant
| `columns`| {String: [DbColumn](DbColumn)} Object| data columns definitions | 
| `pk` | [`String`] | the list of column names considered as the "primary key"| Has to physical sense, but still worth declaring as a logical metadata, e. g. for the view to be used as a [DbReference](DbReference) target.
| `sql` | `String` | The SQL query source | Part of `CREATE VIEW` after `AS`. May end with `WITH CHECK OPTION` etc.
| `specification` | `String` | Part of `CREATE VIEW` between the view name and `AS` | May contain a custom column list (unrelated to `columns`) and some vendor specific options
| `options` | `String` |  SQL code to place between `CREATE` and `VIEW` | `RECURSIVE` and so on.

# Sample description file
```js
module.exports = {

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