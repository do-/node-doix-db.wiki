`DbReference` is an object representing the fact that values stored in some [DbColumn](DbColumn) are unambiguously tied to records in some relation in the same database. 

For regular tables, it can be used to build a corresponding [foreign key](https://en.wikipedia.org/wiki/Foreign_key).

For other table like objects (SQL views etc.) foreign keys may not be available, but `DbReference` still can be used to perform automatic query building and similar tasks.