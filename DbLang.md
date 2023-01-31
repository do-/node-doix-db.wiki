`DbLang` is the common ancestor for classes representing different dialects of SQL and, possibly, other database programming languages.

The base implementation mostly follows [ANSI SQL](https://github.com/ronsavage/SQL).

An instance of `DbLang` or its descendant must be available as the `.lang` property of each [DbPool](DbPool) and each [DbModel](DbModel).

# Methods

## `genCreateMockView`
For a given object [DbView](DbView) `view`, returns the `CREATE VIEW ...` statement text describing a view containing all `view.columns` and exactly one row with all `NULL` values.

## `getCanonicalTypeName`
For a given string `type` representing some name of data type acceptable by the database product, must return a unique name for all aliases of this type. For example, if `DECIMAL` and `NUMERIC` mean the same thing, it must return either `'DECIMAL'` or `'NUMERIC'` for both.

The base implementation just converts the incoming string [toUpperCase ()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toUpperCase).

## `getDbObjectClass`
Implements the [duck typing](https://en.wikipedia.org/wiki/Duck_typing), like: _"if it has columns and an SQL query source, it's a view"_. For a given plain Object `o`, returns a [DbObject](DbObject) class descendant to be instantiated with `o`. In the base version:
* if `o` has no `columns` property, throws an error;
* if `o` has the `sql` property, returns [DbView](DbView);
* otherwise, returns [DbTable](DbTable).

## `getDbObjectName`
For a given object [DbObject](DbObject) `o`, returns `[quoteName (schemaName) + '.' +] quoteName (localName)`.

## `getDbColumnTypeDim`
For a given object [DbColumn](DbColumn) `col`, returns `${col.type}[(${col.size}[,${col.scale}])]`.

## `isUnaryOperator`
For a given `String`, returns a Boolean meaning whether the incoming string is a unary operator, like `IS NULL` or `IS NOT NULL`.

## `genComparisonRightPart`
For a given [DbQueryTableColumnComparison](DbQueryTableColumnComparison) `filter`, returns a string to be appended to `filter.expr` right to the operator: like, `'?'` for simple binary operators, `'? AND ?'` for BETWEEN, `(?,?...?)` for IN etc. As a side effect, may modify `filter.expr` directly (in which case must return `null`) to implement non standard operators via actual function calls and other syntax elements.

## `quoteName`
Quotes the given `name` according to [ANSI SQL-99](https://github.com/ronsavage/SQL/blob/master/sql-99.bnf) standard: with double quotes.

## appendFilter
Given a given String `sql`, an Array of `params`, and a `{expr, params}` object called `filter`, this method pushes all `filter.params` into `params` and returns `sql + filter.expr`.

## `toParamsSql`
For a given [DbQuery](DbQuery), returns an Array of parameters with the SQL text appended to the end of it. Does the `DbQuery.toParamsSql`'s job. Not to be invoked directly.