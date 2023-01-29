`DbQueryTable` is a class representing a part of the [DbQuery](DbQuery)'s `FROM` clause.

Although it's called "...Table" and, in simple case, its instance is related to some regular data table, in general, this data source may be any table like record set: a SQL VIEW, a function call etc. Anyway, in the context of the query it's meant to be a "table" of some kind.