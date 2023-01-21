`DbLang` is a base class containing a collection of methods for generating/transforming texts in SQL (DML, DDL etc.) 

Descendants of this class should correspond to specific SQL dialects and, possibly, other database related programming languages.

An instance of `DbLang` or its descendant must be available as `.lang` property of each [DbPool](DbPool).

# Methods
## `quoteName`
Quotes the given `name` according to [ANSI SQL-99](https://github.com/ronsavage/SQL/blob/master/sql-99.bnf) standard: with double quotes.

## `splitName`
For a given object `o` with a string property `name`, sets two properties:
* `schemaName`: the part of `name` from the start to the first `'.'` character, or `null` if no `'.'` found;
* `localName`: the part of `name` from the first `'.'` character to the end, or `name` if no `'.'` found.

## `adjustDbObject`
For a given object [DbObject](DbObject) `o`, calculates all common parts used in SQL, DDL statements such as fully qualified names, type definitions etc.

## `adjustDbRelation`
Part of `adjustDbObject` specific for [DbRelation](DbRelation): calls `adjustDbColumn` for each of the `columns`.

## `adjustDbColumn`
For a given [DbColumn](DbColumn), calculates all common parts used in SQL, DDL statements such as fully qualified name, type definition etc.

## `adjustDbColumnName`
For a given [DbColumn](DbColumn), sets its `qName` as `quoteName (name)`

## `adjustDbObjectName`
For a given object [DbObject](DbObject) `o`:
* sets `schemaName` and `localName` by calling `splitName (o)`
* sets `qName` as `[quoteName (schemaName) + '.' +] quoteName (localName)`