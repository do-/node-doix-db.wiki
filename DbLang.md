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

## `getDbObjectName`
For a given object [DbObject](DbObject) `o`, returns `[quoteName (schemaName) + '.' +] quoteName (localName)`.