`DbReference` is an object representing the fact that values stored in some [DbColumn](DbColumn) are unambiguously tied to records in some relation in the same database. 

For regular tables, it can be used to build a corresponding [foreign key](https://en.wikipedia.org/wiki/Foreign_key).

For other table like objects (SQL views etc.) foreign keys may not be available, but `DbReference` still can be used to perform automatic query building and similar tasks.

# Properties

| Name | Type | Description
| ------| -- |-- |
| `column` | [DbColumn](DbColumn) | parent to this reference
| `relation` | `String` | Name of the relation targeted by this reference 
| `on` | `Object` | Actions to use by the foreign key
| `on.DELETE` | `String` | Action for the the foreign key's `ON DELETE` clause