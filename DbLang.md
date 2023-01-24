`DbLang` is a base class for representing different dialects of SQL and, possibly, other database programming languages.

An instance of `DbLang` or its descendant must be available as the `.lang` property of each [DbPool](DbPool) and each [DbModel](DbModel).

# Methods
## `getDbObjectClass`
Implements the [duck typing](https://en.wikipedia.org/wiki/Duck_typing), like: _"if it has columns and an SQL query source, it's a view"_. For a given plain Object `o`, returns a [DbObject](DbObject) class descendant to be instantiated with `o`. In the base version:
* if `o` has no `columns` property, throws an error;
* if `o` has the `sql` property, returns [DbView](DbView);
* otherwise, returns [DbTable](DbTable).

## `quoteName`
Quotes the given `name` according to [ANSI SQL-99](https://github.com/ronsavage/SQL/blob/master/sql-99.bnf) standard: with double quotes.

## `getDbObjectName`
For a given object [DbObject](DbObject) `o`, returns `[quoteName (schemaName) + '.' +] quoteName (localName)`.

## `getDbColumnTypeDim`
For a given object [DbColumn](DbColumn) `col`, returns `${col.type}[(${col.size}[,${col.scale}])]`.