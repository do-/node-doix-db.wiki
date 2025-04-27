`doix-db` is an extension to the [doix](https://github.com/do-/node-doix) framework for working with relational databases. 

# tl;dr

Connect to [PostgreSQL](https://github.com/do-/node-doix-db-postgresql/wiki#tldr) or to [ClickHouse](https://github.com/do-/node-doix-db-clickhouse/wiki#tldr) and hack on.

* [DbClient](DbClient) — the database API available to `doix` [Job](https://github.com/do-/node-doix/wiki/Job)s;
* [DbModel](DbModel) — the set of classes representing the database structure;
* [DbQuery](DbQuery) — a `DbModel` based `SELECT` builder;
* [DbMigrationPlan](DbMigrationPlan) — a `DbModel` based deployment automation tool;
* [DbLang](DbLang) — a set of SQL generating functions for miscellaneous application tasks. 

For each individual DBMS product, it requires a specific library, such as:
* [doix-db-postgresql](https://github.com/do-/node-doix-db-postgresql)
* [doix-db-clickhouse](https://github.com/do-/node-doix-db-clickhouse)

# Reference
* [DbLang](DbLang)
* [DbPool](DbPool)
  * [DbClient](DbClient)
    * [DbCall](DbCall)
* [DbModel](DbModel)
  * [DbSchema](DbSchema)
    * [DbObject](DbObject)
      * [DbRelation](DbRelation): [DbTable](DbTable), [DbView](DbView) (+[DbQueue](DbQueue))
        * [DbColumn](DbColumn)
          * [DbReference](DbReference)
          * [DbType](DbType)
            * [DbTypeArithmetic](DbTypeArithmetic)
              * [DbTypeArithmeticFixed](DbTypeArithmeticFixed)
              * [DbTypeArithmeticFloat](DbTypeArithmeticFloat)
              * [DbTypeArithmeticInt](DbTypeArithmeticInt)
            * [DbTypeCharacter](DbTypeCharacter)
            * [DbTypeTemporal](DbTypeTemporal)
              * [DbTypeDate](DbTypeDate)
              * [DbTypeTimestamp](DbTypeTimestamp)
        * [DbIndex](DbIndex)
        * [DbTrigger](DbTrigger)
      * [DbRoutine](DbRoutine): [DbProcedure](DbProcedure), [DbFunction](DbFunction)
        * [DbRoutineParameter](DbRoutineParameter)
    * [DbSchemaSource](DbSchemaSource)
      * [DbObjectMerger](DbObjectMerger)
* [DbQuery](DbQuery)
  * [DbQueryColumn](DbQueryColumn)
  * [DbQueryTable](DbQueryTable)
    * [DbQueryTableColumnComparison](DbQueryTableColumnComparison)
  * [DbQueryOr](DbQueryOr)
* [DbMigrationPlan](DbMigrationPlan)
* [DbCsvPrinter](DbCsvPrinter)