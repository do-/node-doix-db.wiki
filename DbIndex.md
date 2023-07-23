`DbIndex` is a [DbObject](DbObject) descendant describing a (secondary) [index](https://en.wikipedia.org/w/index.php?title=Database_index&oldid=1165044408) (normally, a bound to a [DbTable](DbTable)).

# Properties
| Name | Type | Description
| ------| -- |-- |
| `relation`| [DbRelation](DbRelation)| Table, view etc. which this index belongs to|
| `name` | `String` | Logical name (identifier) of this index
| `schemaName`| `String` | Part of `name` from the beginning to the first `'.'` char, or `null`.
| `localName`| `String` | Part of `name` from the first `'.'` char to the end, or the copy of `name`.
| `qName` | `String` | Quoted name of this column, good for SQL (DDL etc.)
