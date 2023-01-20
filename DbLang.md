`DbLang` is a base class containing a collection of methods for generating/transforming texts in SQL (DML, DDL) and, possibly, other database related programming languages.

Methods of this class have no access to any database on their own, they deal with command texts only.

An instance of `DbLang` or its descendant must be available as `.lang` property of each [DbPool](DbPool).

# Methods
## `quoteName (name)`
Quotes the given `name` according to [ANSI SQL-99](https://github.com/ronsavage/SQL/blob/master/sql-99.bnf) standard: with double quotes.